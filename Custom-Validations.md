````TypeScript
@validation('numberThatMustNotBeNamed', 'Optional Label')
const myValidation: Validation = 
   (value: any, type: SchemaType, field: SchemaField, config?: ValidationConfig, params?: { magicNumber }) =>
        value == params.magicNumber ? [`Must not equal magic number: ${params.magicNumber}`] : [];

````
````TypeScript
@field('someField', 'Some Field', {customValidations: getValidation('numberThatMustNotBeNamed', { magicNumber: '1' })})
someField: string;
````

Related types
```` TypeScript
// You will need to implement a function that implements this
export type Validation<T = void> =
    (value: any, type: SchemaType, field: SchemaField, config?: ValidationConfig, params?: T) => string[]

export enum ValidationSeverity {
    Info,
    Warning,
    Error
}

export enum ValidationTime {
    Save,
    Finalize
}

export type ValidationConfig = {
    severity: ValidationSeverity
    time: ValidationTime
}

// This is what can be added to a field or type to "call" the validation
export type CustomValidation ={
    id: SchemaElementId;
    name: string;
    label: string;
    parameters: any;
}

````