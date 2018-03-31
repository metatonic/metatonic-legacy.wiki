To install

````bash
npm install --save metatonic-core metatonic-react metatonic-redux metatonic-react-redux 
````


Super basic single form boilerplate
````TypeScript
let metatonicApp = createMetatonicReduxApp();
let inititialFormState = await fetchInitialFormState(metatonicApp.contexts.default, 'Home', 1);
let appReducer = combineReducers({
    homeForm: metatonicApp.createFormReducer({
        formId: 'homeForm',
        contexts: 'default' // not really needed but here to show you that you can have multiple metatonic setups
    })
})
let store = createStore(, inititialFormState, applyMiddleware(metatonicApp));

ReactDOM.render(
    <Provider store={store}>
        <App />
    </Provider>,
    document.getElementById('root')
);


let HomeMetaForm = connect(
    ({homeForm}) => homeForm
     (dispatch)  => { onFormEvent: (action) => dispatch({...action, meta: { formId: 'homeForm' } }) }
)(MetaForm);


export class App extends React.Component {
    render() {
	    <HomeMetaForm />
    }
}
````

