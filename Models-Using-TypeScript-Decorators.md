````TypeScript
import { model, field, Text } from 'metatonic-core';
import { State } from './state'

@model()
export class Address {
    @field(Text, 'Address Line 1', { maxLength: 50 })
    address1;

    @field(Text, 'Address Line 2', { maxLength: 50 })
    address2;

    @field(Text, 'City', { maxLength: 50 })
    city;

    @select(State, 'State', { maxLength: 50 })
    state;

    @field(Text, 'City', { maxLength: 50 })
    zip;
}
````