To install

````bash
npm install --save metatonic-core metatonic-react metatonic-redux metatonic-react-redux 
````


Super basic single form boilerplate
````TypeScript
let metatonicApp = createMetatonicReduxApp();
let appReducer = combineReducers({
    homeForm: metatonicApp.createFormReducer({
        formId: 'homeForm',
        contexts: 'default' // not really needed but here to show you that you can have multiple metatonic setups
    })
})
let store = createStore(appReducer, inititialFormState, applyMiddleware(metatonicApp));

let HomeMetaForm = connect(
    ({homeForm}) => metatonicApp.mapStateToProps(homeForm)
     (dispatch)  => metatonicApp.mapStateToDispatch('homeForm')(dispatch) }
)(MetaForm);


export class App extends React.Component {
    render() {
	    <HomeMetaForm />
    }
}
await metatonicApp.loadForm('homeForm', 'Home', 1); // Don't need to wait if we don't want to, async and sync rendering both supported

ReactDOM.render(
    <Provider store={store}>
        <App />
    </Provider>,
    document.getElementById('root')
);
````

