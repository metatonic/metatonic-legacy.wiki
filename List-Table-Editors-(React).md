````TypeScript
@multiEditorFor("", FieldSet)
export class Repeater<TData, TSchemaType extends AnyTypeParameterType, TState> extends BaseEditor<TData[], TSchemaType, BaseEditorModel<TData[]>, TState> {
    render() {
        return this.value().map((item, index) =>
            <div>
                <FieldEditor
                    field={Object.assign({multiple: false}, this.field())}
                    value={item}
                    context={createContext(this.field(), this.context(), index)}
                    fieldState={this.props.fieldState.children[index]}
                    resources={this.props.resources}
                />
            </div>
        );
    }
}
````