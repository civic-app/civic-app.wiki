Useful Resources:
- React
- [React Native](https://facebook.github.io/react-native/docs/tutorial.html)
- [Redux: [github page](https://github.com/reduxjs/redux), which includes resources
- [Sagas](https://redux-saga.js.org/docs/introduction/BeginnerTutorial.html)
- Blog that describes a lot of the same organizational practices: https://jaysoo.ca/2016/02/28/organizing-redux-application/
- [Javascript resources](https://docs.google.com/document/d/1P7sIZPMt4qun6JMG7BMZOyzPNwpqkUD2zXnJHACepGw/edit)

### Organization: Where does a file live?
- Overall, we adhere to the idea of organizing by feature rather than file type, with the idea that you are more likely to be using and changing files together in the same a feature ([good explanation](https://jaysoo.ca/2016/02/28/organizing-redux-application/#rule-1-organize-by-feature)), so the default, is that files around a screen go in src/screens/<YourScreen>
- However, some modules are more cross-cutting concerns, and used across multiple features, like favorites, or are outside interactions that should be isolated, like firebase.  These live in their own modules outside screens, and can be imported into other screens and modules.  Let's call these theme modules.

### Containers
- Connected components are responsible for getting the data from the redux store to the view component, and wrapping action creators in redux dispatch.  Usually these components should have minimal view logic.  We suffix these components with 'Container' ex: ScreenContainer, CandidateContainer, etc.  If the view and the container are pretty small, it is fine to put them in the same file.

### Redux
- Essentially a redux module should provide a public api for interacting with that reducer (action creators and selectors exported as functions), to encapsulate the actual internal implementation of the reducer.
- The redux module should export selectors for accessing the data in it.  These may be used in a container's mapStateToProps, or viewSelectors modules, if the component state requires more complex transformations.
  - ex: the match reducer exports simple selectors: 
```
export const getSurveyQuestions = (state) => (
  state[MATCH_NAMESPACE][SURVEY_NAMESPACE]
);
```
https://github.com/civic-app/civic-app/blob/a19c303cb73a25ff71e431f938f643a528ead288/src/match/redux.js#L9-L11,
which are used in a container,
```
function mapStateToProps(state){
  return {
    questionResponses : getQuestionResponses(state),
    index : getIndex(state),
    totalNumQuestions: getTotalNumQuestions(state),
    surveyQuestions: getSurveyQuestions(state),
    questionKeys: getQuestionKeys(state),
    databaseArgs: getDatabaseArgs(state)
  }
}
```
https://github.com/civic-app/civic-app/blob/a19c303cb73a25ff71e431f938f643a528ead288/src/screens/Survey/redux/containers/Container_Question.js#L21-L30
and a more complex view selector: 
```
const getMatchTabProps = (state, candidateId) => {
  const userPositions = getUserPositions(state);
  const candidatePositions = getPositionsForCandidate(state, candidateId);
  const surveyQuestions = getSurveyQuestions(state);

  const issueMatchData = (candidatePositions && userPositions && surveyQuestions) ?
    Object.keys(userPositions).map(
      questionId => {
        const userResponse = getPositionResponse(questionId, userPositions);
        const candidateResponse = getPositionResponse(questionId, candidatePositions);
        // TODO: how to handle neutral user
        const agreesWithUser = isAgreement(userResponse, candidateResponse) || isUserNeutral(userResponse);
        return {
          id: questionId,
          type: surveyQuestions[questionId] && surveyQuestions[questionId].type || 'other',
          body: candidatePositions[questionId].explanation,
          agreesWithUser: agreesWithUser
        }
      }
    ) : [];


  return {
    matchPercent: getMatchPercent(state, candidateId),
    issueMatchData,
  };
};
```
https://github.com/civic-app/civic-app/blob/a19c303cb73a25ff71e431f938f643a528ead288/src/screens/CandidateDetail/viewSelectors.js#L32-L57
- We largely follow the [ducks pattern](https://medium.com/@scbarrus/the-ducks-file-structure-for-redux-d63c41b7035c), which means that action creators, selectors and reducers are all co-located in the redux module

### View Selectors
- As described above, sometimes components need to combine and transform data from multiple reducers. Simple combinations van be done in the mapStateToProps function, but it can be helpful to abstract more complex transformations, and encapsulate them in a viewSelectors module;  ex: https://github.com/civic-app/civic-app/blob/develop/src/screens/CandidateDetail/viewSelectors.js
- View selectors should normally be co-located with the views they serve, but there might be times when multiple views share the same view transformation logic, so there could be view selectors modules in theme modules as well as screen modules.

### Sagas
- Sagas are in charge of control flow.  They make api calls, and dispatch actions to populate the redux store.
- Components should fetch data by dispatching an action that triggers a saga, which then calls the api method, and dispatches a success action with the response to populate the reducer.

### Api
- We try to isolate api interactions to their own modules in order to encapsulate the logic of mapping data to the shape the app wants, and the knowledge of where the data is coming from.  This should make it easier to switch data sources