<html>
<body>
<!--StartFragment--><!-- obsidian --><h2 data-heading="What the code does today">What the code does today</h2>
<ul>
<li><strong>Property grid hook.</strong> <a href="AGS.Editor/GUI/frmMain.cs#L426" data-href="AGS.Editor/GUI/frmMain.cs#L426" class="internal-link">frmMain.cs:426</a> forwards <code>e.ChangedItem.Label</code> and <code>e.OldValue</code>. <a href="AGS.Editor/GUI/GUIController.cs#L1814" data-href="AGS.Editor/GUI/GUIController.cs#L1814" class="internal-link">GUIController.cs:1814</a> then calls <code>PropertyChanged</code> on both the component and the pane. Three catches:
<ul>
<li><code>Label</code> is the <strong>display name</strong>, not the property name.</li>
<li>With <strong>multi-selection</strong> there is only one <code>OldValue</code>, not one per object.</li>
<li>For <strong>reference-type values that are edited in place</strong> (CustomProperties, Interactions), the old and new values are the same object.</li>
</ul>
</li>
<li><strong>Side effects inside <code>OnPropertyChanged</code>.</strong> In the GUI editor, changing <code>Image</code> resizes buttons, and a rejected <code>Name</code> is reverted by hand (<a href="AGS.Editor/Panes/GUIEditor.cs#L143-L209" data-href="AGS.Editor/Panes/GUIEditor.cs#L143-L209" class="internal-link">GUIEditor.cs:143-209</a>). In the Room editor, changing a character's starting room updates the character layer. A plain "set property X back to its old value" would not undo these extra changes.</li>
<li><strong>IDs are positional.</strong> <code>GUI.DeleteControl</code> renumbers <code>ID</code> and <code>ZOrder</code> (<a href="AGS.Types/GUI.cs#L154" data-href="AGS.Types/GUI.cs#L154" class="internal-link">GUI.cs:154</a>). Room objects do the same (<a href="AGS.Editor/Panes/Room/RoomEditFilters/ObjectsEditorFilter.cs#L158" data-href="AGS.Editor/Panes/Room/RoomEditFilters/ObjectsEditorFilter.cs#L158" class="internal-link">ObjectsEditorFilter.cs:158</a>), and so do view loops and frames. An ID can't be used as an object's identity in history.</li>
<li><strong>Plain reflection isn't enough.</strong> <code>GUIButton</code>, <code>RoomObject</code>, <code>Character</code>, <code>RoomRegion</code> and others implement <code>ICustomTypeDescriptor</code>. Undo has to set values through <code>TypeDescriptor</code>/<code>PropertyDescriptor</code>, the same way the grid does.</li>
<li><strong>Room masks.</strong> They live in native memory. The only undo is a single, global native buffer (<code>CreateUndoBuffer</code>/<code>RestoreFromUndoBuffer</code>) used in <code>BaseAreasEditorFilter</code>, which handles Ctrl+Z itself. <code>ExportAreaMask</code>/<code>ImportAreaMask</code> exist and could be used for snapshots.</li>
<li><strong>Script editors</strong> already have Undo/Redo menu commands (<code>ScriptEditorBase</code>). The new system should plug into the same menu and toolbar slots.</li>
</ul>
<h2 data-heading="Proposed architecture">Proposed architecture</h2>
<ol>
<li>
<p><strong><code>IEditOperation</code></strong>: <code>Do()</code>, <code>Undo()</code>, <code>Description</code>, and optionally <code>bool TryMerge(IEditOperation next)</code> for coalescing.</p>
</li>
<li>
<p><strong><code>UndoRedoHistory</code></strong>: one per pane. It keeps an undo stack and a redo stack with a capacity limit, a "save point" marker, and a <code>HistoryChanged</code> event that drives the menu/toolbar state. It knows nothing about the type of object being edited. History is discarded when the pane closes; both tickets already agree on this.</p>
</li>
<li>
<p><strong>A mix of both of CW's options:</strong></p>
<ul>
<li><strong>Generic, self-contained operations:</strong>
<ul>
<li><code>PropertyChangeOp</code> (object references, a <code>PropertyDescriptor</code>, old and new values for each object)</li>
<li><code>ListInsertOp</code>/<code>ListRemoveOp</code> (an <code>IList</code>, the item instance, its index)</li>
<li><code>CompoundOp</code> (a group of operations applied as one)</li>
</ul>
</li>
<li><strong>An editor context</strong> (<code>IUndoContext</code>, implemented by each pane): operations call it after they apply data, for things that aren't data. For example: refresh the canvas or grid, raise <code>NotifyClientsGUIControlAddedOrRemoved</code>, fix up renumbered IDs, re-select objects.</li>
</ul>
<p>Data changes stay in the operations and UI side effects stay in the pane, so pane code isn't duplicated.</p>
</li>
<li>
<p><strong>Recording edits as transactions.</strong> Instead of inferring changes from <code>OnPropertyChanged</code>'s <code>(label, oldValue)</code>, the pane does this:</p>
<ul>
<li>opens a transaction over the affected objects, which snapshots their browsable property values;</li>
<li>lets the existing code run unchanged, side effects included;</li>
<li>closes the transaction, which diffs the snapshots and records the differences as one <code>CompoundOp</code>.</li>
</ul>
<p>This one mechanism covers grid edits (including multi-select and the Image→resize side effect), mouse drags, resizes, align/distribute, lock/unlock and Edit Text. A <code>Name</code> change that gets rejected and reverted produces an empty diff, so nothing is recorded. For grid edits, the snapshot happens on selection and is refreshed after each change. The grid has no "changing" event, so this is the only reliable way to get old values.</p>
</li>
<li>
<p><strong>Deleted objects: no GUIDs needed for the planned scope.</strong> Operations keep <strong>references to the actual instances</strong>:</p>
<ul>
<li>Undoing a delete re-inserts <em>the same instance</em> at its old index and renumbers IDs back.</li>
<li>Redoing a paste re-adds the same instance; it does not deserialize the clipboard again.</li>
<li>Every earlier operation still points at a live object.</li>
</ul>
<p>GUIDs only become necessary if instances get replaced while the history is alive, or if history must outlive the pane. See decision D3.</p>
</li>
</ol>
<h2 data-heading="Rollout order">Rollout order</h2>
<ol>
<li><strong>Core.</strong> <code>IEditOperation</code>, <code>UndoRedoHistory</code>, generic operations, the transaction helper, routing Ctrl+Z/Ctrl+Y and menu items through <code>EditorContentPanel</code>, and unit tests in <code>AGS.Editor.Tests</code>. This needs no UI to test.</li>
<li><strong>GUI editor.</strong> Property grid, move/resize (one operation per mouse-down→up), align/distribute, lock, z-order, add, paste, delete, edit text.</li>
<li><strong>View editor.</strong> Frame and loop add/delete/paste/flip/reverse/quick-import, frame properties, sprite assignment.</li>
<li><strong>Room editor.</strong>
<ul>
<li>Objects, characters and edges, using the same patterns.</li>
<li>Mask drawing as a separate kind of operation: a before/after snapshot of the stroke's dirty rectangle, compressed. This replaces the single native buffer.</li>
<li>Room properties.</li>
</ul>
</li>
</ol>
<h2 data-heading="Decisions needed">Decisions needed</h2>

# | Question | My recommendation
-- | -- | --
D1 | Should operations hold their own logic, or should a per-editor OperationManager perform them (CW's two options)? | Mixed: generic operations are self-contained, and pane-specific side effects go through IUndoContext (see above).
D2 | Detect property changes by snapshot/diff, or by explicitly building PropertyChangeOp in each handler? | Snapshot/diff. It is the only option that captures side effects and multi-select correctly.
D3 | Object identity: references, or GUIDs? | References. Revisit only if history must survive a pane closing or reloading.
D4 | Should edits made outside the pane invalidate its history? For example, a sprite deleted in the Sprite Manager while a view's history references it, a character deleted from the tree while the Room editor history references it, or a room reloaded from disk. | Clear the affected pane's history on such events (simplest and safe). The alternative is to mark operations as invalid and skip them.
D5 | Restoring a script name (undo-delete, redo-paste) that another pane has taken in the meantime. | Check for the clash on Do/Undo. Either rename automatically (as paste does now) or refuse and show a message. Needs a choice.
D6 | Room editor: what should undo do when the operation belongs to a layer that isn't active (Eric: "don't change things the user can't see")? | Switch to that layer and select the affected item, then apply.
D7 | Should undo/redo restore the selection? | Yes: select the affected objects.
D8 | Which changes count as document changes and which as view state? GUI Locked is saved in the project; the Room design-time Visible/Locked state (DesignModified) and GUI control groups are editor-only. | Record Locked and z-order. Don't record view state or groups.
D9 | Coalescing: should repeated arrow-key nudges or typing in the same field merge into one step? | Merge consecutive operations on the same object set and property within ~1 s.
D10 | History size limit, and memory for room masks: full mask, or dirty rectangle? | Use a count limit (for example 100) plus a byte budget for mask operations. Masks use compressed dirty rectangles. Ivan's idea of spilling history to temp files can wait.
D11 | Delete confirmations (for example, Room object delete asks "Are you sure?"). Remove them once delete can be undone? | Remove them. It's a UX change, so get CW's sign-off.
D12 | Should the undo API go in AGS.Types (public plugin API) or stay in AGS.Editor? | Start in AGS.Editor and expose it later.
D13 | Scope: which panes are left out? | Dialogs are out (they mix in Scintilla's own undo). Room backgrounds are out at first (large, native data). Panes that only use the property grid (Character, Inventory and others) could get history almost for free from step 1. Decide whether to include them.
D14 | Ctrl+Z when a text box or the property grid has focus | The focused text control wins, and the pane's history only handles it otherwise. This needs care in key routing.
D15 | Should the dirty flag (Room.Modified) go back to clean when undo reaches the save point? | Nice to have. It is supported by the save-point marker.
D16 | Target branch: upstream master (ags4) or 3.6? It affects which AGS.Types changes are acceptable. | Needs CW's call.


<h2 data-heading="Open doubts to check while prototyping">Open doubts to check while prototyping</h2>
<ul>
<li>Whether the <code>PropertyGrid</code>'s <code>OldValue</code> is usable at all with multi-selection. This doesn't matter if D2 goes with snapshots.</li>
<li>Type editors that change collections in place (CustomProperties, Interactions): they need a deep copy in the snapshot, or they are left out of history at first.</li>
<li>Expandable nested properties (where <code>ChangedItem.Parent</code> isn't the root object) and struct values such as <code>Size</code> and <code>Point</code>.</li>
<li><code>GUIControlGroup</code> state after undoing a delete of a control that was in a group.</li>
</ul><!--EndFragment-->
</body>
</html>## What the code does today

- **Property grid hook.** [[frmMain.cs:426](https://github.com/adventuregamestudio/ags/wiki/AGS.Editor/GUI/frmMain.cs#L426)](AGS.Editor/GUI/frmMain.cs#L426) forwards `e.ChangedItem.Label` and `e.OldValue`. [[GUIController.cs:1814](https://github.com/adventuregamestudio/ags/wiki/AGS.Editor/GUI/GUIController.cs#L1814)](AGS.Editor/GUI/GUIController.cs#L1814) then calls `PropertyChanged` on both the component and the pane. Three catches:
  - `Label` is the **display name**, not the property name.
  - With **multi-selection** there is only one `OldValue`, not one per object.
  - For **reference-type values that are edited in place** (CustomProperties, Interactions), the old and new values are the same object.
- **Side effects inside `OnPropertyChanged`.** In the GUI editor, changing `Image` resizes buttons, and a rejected `Name` is reverted by hand ([[GUIEditor.cs:143-209](https://github.com/adventuregamestudio/ags/wiki/AGS.Editor/Panes/GUIEditor.cs#L143-L209)](AGS.Editor/Panes/GUIEditor.cs#L143-L209)). In the Room editor, changing a character's starting room updates the character layer. A plain "set property X back to its old value" would not undo these extra changes.
- **IDs are positional.** `GUI.DeleteControl` renumbers `ID` and `ZOrder` ([[GUI.cs:154](https://github.com/adventuregamestudio/ags/wiki/AGS.Types/GUI.cs#L154)](AGS.Types/GUI.cs#L154)). Room objects do the same ([[ObjectsEditorFilter.cs:158](https://github.com/adventuregamestudio/ags/wiki/AGS.Editor/Panes/Room/RoomEditFilters/ObjectsEditorFilter.cs#L158)](AGS.Editor/Panes/Room/RoomEditFilters/ObjectsEditorFilter.cs#L158)), and so do view loops and frames. An ID can't be used as an object's identity in history.
- **Plain reflection isn't enough.** `GUIButton`, `RoomObject`, `Character`, `RoomRegion` and others implement `ICustomTypeDescriptor`. Undo has to set values through `TypeDescriptor`/`PropertyDescriptor`, the same way the grid does.
- **Room masks.** They live in native memory. The only undo is a single, global native buffer (`CreateUndoBuffer`/`RestoreFromUndoBuffer`) used in `BaseAreasEditorFilter`, which handles Ctrl+Z itself. `ExportAreaMask`/`ImportAreaMask` exist and could be used for snapshots.
- **Script editors** already have Undo/Redo menu commands (`ScriptEditorBase`). The new system should plug into the same menu and toolbar slots.

## Proposed architecture

1. **`IEditOperation`**: `Do()`, `Undo()`, `Description`, and optionally `bool TryMerge(IEditOperation next)` for coalescing.
2. **`UndoRedoHistory`**: one per pane. It keeps an undo stack and a redo stack with a capacity limit, a "save point" marker, and a `HistoryChanged` event that drives the menu/toolbar state. It knows nothing about the type of object being edited. History is discarded when the pane closes; both tickets already agree on this.
3. **A mix of both of CW's options:**
   - **Generic, self-contained operations:**
     - `PropertyChangeOp` (object references, a `PropertyDescriptor`, old and new values for each object)
     - `ListInsertOp`/`ListRemoveOp` (an `IList`, the item instance, its index)
     - `CompoundOp` (a group of operations applied as one)
   - **An editor context** (`IUndoContext`, implemented by each pane): operations call it after they apply data, for things that aren't data. For example: refresh the canvas or grid, raise `NotifyClientsGUIControlAddedOrRemoved`, fix up renumbered IDs, re-select objects.

   Data changes stay in the operations and UI side effects stay in the pane, so pane code isn't duplicated.
4. **Recording edits as transactions.** Instead of inferring changes from `OnPropertyChanged`'s `(label, oldValue)`, the pane does this:
   - opens a transaction over the affected objects, which snapshots their browsable property values;
   - lets the existing code run unchanged, side effects included;
   - closes the transaction, which diffs the snapshots and records the differences as one `CompoundOp`.

   This one mechanism covers grid edits (including multi-select and the Image→resize side effect), mouse drags, resizes, align/distribute, lock/unlock and Edit Text. A `Name` change that gets rejected and reverted produces an empty diff, so nothing is recorded. For grid edits, the snapshot happens on selection and is refreshed after each change. The grid has no "changing" event, so this is the only reliable way to get old values.
5. **Deleted objects: no GUIDs needed for the planned scope.** Operations keep **references to the actual instances**:
   - Undoing a delete re-inserts *the same instance* at its old index and renumbers IDs back.
   - Redoing a paste re-adds the same instance; it does not deserialize the clipboard again.
   - Every earlier operation still points at a live object.

   GUIDs only become necessary if instances get replaced while the history is alive, or if history must outlive the pane. See decision D3.

## Rollout order

1. **Core.** `IEditOperation`, `UndoRedoHistory`, generic operations, the transaction helper, routing Ctrl+Z/Ctrl+Y and menu items through `EditorContentPanel`, and unit tests in `AGS.Editor.Tests`. This needs no UI to test.
2. **GUI editor.** Property grid, move/resize (one operation per mouse-down→up), align/distribute, lock, z-order, add, paste, delete, edit text.
3. **View editor.** Frame and loop add/delete/paste/flip/reverse/quick-import, frame properties, sprite assignment.
4. **Room editor.**
   - Objects, characters and edges, using the same patterns.
   - Mask drawing as a separate kind of operation: a before/after snapshot of the stroke's dirty rectangle, compressed. This replaces the single native buffer.
   - Room properties.

## Decisions needed

| # | Question | My recommendation |
|---|---|---|
| D1 | Should operations hold their own logic, or should a per-editor OperationManager perform them (CW's two options)? | Mixed: generic operations are self-contained, and pane-specific side effects go through `IUndoContext` (see above). |
| D2 | Detect property changes by snapshot/diff, or by explicitly building `PropertyChangeOp` in each handler? | Snapshot/diff. It is the only option that captures side effects and multi-select correctly. |
| D3 | Object identity: references, or GUIDs? | References. Revisit only if history must survive a pane closing or reloading. |
| D4 | Should edits made outside the pane invalidate its history? For example, a sprite deleted in the Sprite Manager while a view's history references it, a character deleted from the tree while the Room editor history references it, or a room reloaded from disk. | Clear the affected pane's history on such events (simplest and safe). The alternative is to mark operations as invalid and skip them. |
| D5 | Restoring a script name (undo-delete, redo-paste) that another pane has taken in the meantime. | Check for the clash on Do/Undo. Either rename automatically (as paste does now) or refuse and show a message. Needs a choice. |
| D6 | Room editor: what should undo do when the operation belongs to a layer that isn't active (Eric: "don't change things the user can't see")? | Switch to that layer and select the affected item, then apply. |
| D7 | Should undo/redo restore the selection? | Yes: select the affected objects. |
| D8 | Which changes count as document changes and which as view state? GUI `Locked` is saved in the project; the Room design-time Visible/Locked state (`DesignModified`) and GUI control groups are editor-only. | Record `Locked` and z-order. Don't record view state or groups. |
| D9 | Coalescing: should repeated arrow-key nudges or typing in the same field merge into one step? | Merge consecutive operations on the same object set and property within ~1 s. |
| D10 | History size limit, and memory for room masks: full mask, or dirty rectangle? | Use a count limit (for example 100) plus a byte budget for mask operations. Masks use compressed dirty rectangles. Ivan's idea of spilling history to temp files can wait. |
| D11 | Delete confirmations (for example, Room object delete asks "Are you sure?"). Remove them once delete can be undone? | Remove them. It's a UX change, so get CW's sign-off. |
| D12 | Should the undo API go in `AGS.Types` (public plugin API) or stay in `AGS.Editor`? | Start in `AGS.Editor` and expose it later. |
| D13 | Scope: which panes are left out? | Dialogs are out (they mix in Scintilla's own undo). Room backgrounds are out at first (large, native data). Panes that only use the property grid (Character, Inventory and others) could get history almost for free from step 1. Decide whether to include them. |
| D14 | Ctrl+Z when a text box or the property grid has focus | The focused text control wins, and the pane's history only handles it otherwise. This needs care in key routing. |
| D15 | Should the dirty flag (`Room.Modified`) go back to clean when undo reaches the save point? | Nice to have. It is supported by the save-point marker. |
| D16 | Target branch: upstream `master` (ags4) or 3.6? It affects which `AGS.Types` changes are acceptable. | Needs CW's call. |

## Open doubts to check while prototyping

- Whether the `PropertyGrid`'s `OldValue` is usable at all with multi-selection. This doesn't matter if D2 goes with snapshots.
- Type editors that change collections in place (CustomProperties, Interactions): they need a deep copy in the snapshot, or they are left out of history at first.
- Expandable nested properties (where `ChangedItem.Parent` isn't the root object) and struct values such as `Size` and `Point`.
- `GUIControlGroup` state after undoing a delete of a control that was in a group.