````TypeScript
@selectFor("Record", InputBoxLabelContainer)
export class DropdownSelect extends BaseEditor<any, SchemaRecordTypeParameters, BaseEditorModel<any>, void> {
    render() {
        return (
            <select value={this.value()} id={this.uniqueId()} onChange={(value) => this.notifyChanged(value)} className={fieldInputClasses(this.field())}>
                {this.type().items.map(item =>
                    <option value={item.$value}>{item.$description}</option>
                )}
            </select>
        );
    }
}
````