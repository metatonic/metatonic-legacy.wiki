# Metatonic + React and Redux

To install

````bash
npm install --save metatonic-core metatonic-react metatonic-redux metatonic-react-redux 
````


Super basic single form boilerplate
````TypeScript
let metatonicApp = createMetatonicReduxApp();
let context = metatonicApp.contexts.default;
let appReducer = combineReducers({
    homeForm: context.createFormReducer({
        formId: 'homeForm',
        contexts: 'default' // not really needed but here to show you that you can have multiple metatonic setups
    })
})
let store = createStore(appReducer, inititialFormState, applyMiddleware(metatonicApp));

let HomeMetaForm = connect(
    ({homeForm}) => context.mapStateToProps(homeForm)
     (dispatch)  => context.mapStateToDispatch('homeForm')(dispatch) }
)(MetaForm);


export class App extends React.Component {
    render() {
	    <HomeMetaForm />
    }
}
await context.loadForm('homeForm', 'Home', 1); // Don't need to wait if we don't want to, async and sync rendering both supported

ReactDOM.render(
    <Provider store={store}>
        <App />
    </Provider>,
    document.getElementById('root')
);
````

# Angular, Vue, Ember, AnuglarJs, Knockout, Backbone, VueX, Flux, etc
Right now React and Redux are the only view and state layers that have implementations but metatonic was designed to be able to be extended with plugins for any view library that works well with one way binding and should work well with any flux/redux style view management solution that accepts actions/events and gives state object(s).  In fact the react and redux layers are really just official plugins themselves.

# Server
```` TypeScript
import express from 'express';
import {metatonicServer} from 'metatonic-server'
import * as dbDriver from 'metatonic-couchbase'
var app = express()

function getContextFromRequest(req) {
   // authorization code
}

app.all('/api/records', metaonicServer.recordRequestHandler(dbDriver, getContextFromRequest);

````