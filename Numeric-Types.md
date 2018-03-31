Metatonic has the following numeric types: Decimal, Floating, Integer

The all have the following functions:
````TypeScript
    toDataString(): string;
    toDisplayString(): string;
    toEditorString(): string;
    format(formatString?: string): string;
    hasValue(): boolean;
    lessThan(x: ValueDataType|string): boolean|null;
    greaterThan(x: ValueDataType|string): boolean|null;
    equals(x: ValueDataType|string): boolean|null;
````