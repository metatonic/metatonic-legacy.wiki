# Record Types

# Numeric Types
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

# Quantity Types
Quantities are just a number combine with a unit either hardcoded or user selectable

# Date Time Types
Metatonic has the following date time types: Date, Time, DateTime, TimeStamp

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

# Text Types
Metatonic supports the following text types: text, tel, email, password, url
More are planned down the road along with masks able to be specified for text types