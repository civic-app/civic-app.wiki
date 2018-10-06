Useful Resources:
- React
- Redux
- Sagas
- Blog that describes a lot of the same organizational practices: https://jaysoo.ca/2016/02/28/organizing-redux-application/

#### Organization: Where does a file live?
- Overall, we adhere to the idea of organizing by feature rather than file type, with the idea that you are more likely to be using and changing files together in the same a feature ([good explanation](https://jaysoo.ca/2016/02/28/organizing-redux-application/#rule-1-organize-by-feature)), so the default, is that files around a screen go in src/screens/<YourScreen>
- However, some modules are more cross-cutting concerns, and used across multiple features, like favorites, or are outside interactions that should be isolated, like firebase.  These live in their own modules outside screens, and can be imported into other screens and modules.

#### Containers
- Connected components are responsible for getting the data from the redux store to the view component, and wrapping action creators in redux dispatch.  Usually these components should have minimal view logic.  We suffix these components with 'Container' ex: ScreenContainer, CandidateContainer, etc.  If the view and the container are pretty small, it is fine to put them in the same file.

#### Redux
- Essentially a redux module should provide a public api for interacting with that reducer (action creators and selectors exported as functions), to encapsulate the actual internal implementation of the reducer.
- The redux module should export selectors for accessing the data in it.  These may be used in a container's mapStateToProps, or viewSelectors modules, if the component state requires more complex transformations.
  - ex: the match reducer exports simple selectors: 
```
export const getSurveyQuestions = (state) => (
  state[MATCH_NAMESPACE][SURVEY_NAMESPACE]
);
```
https://github.com/civic-app/civic-app/blob/a19c303cb73a25ff71e431f938f643a528ead288/src/match/redux.js#L9-L11, which are used in a container,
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
