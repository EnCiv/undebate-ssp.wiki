The definition for the electionObj that is used by other component to reference the content of an election setup.

```
function Component(props) {
  const {electionOM, ...}=props
  const [electionObj, electionMethods]=electionOM 
  ...
}
```
Whenever the content of electionObj is changed, electionOM will change, which will cause a rerender of the component
Don't depend on electionObj or electionMethods to change to cause a re-render. The change may be deeper. 

It might seem efficient for components to only take properties within electionObj - like questions, and that can be done like this:

```
// don't do this unless it's really needed
function Component(props){
    const [electionObj, electionMethods]=props
    return <Questions={electionObj.questions} >
```
**But** if the component is going to be using helper methods like electionMethods.areQuestionsLocked() that depends on other properties in the electionObj - so the Question component wouldn't rerender in this case.  For this project the number of components that would get rerendered is reasonable so we won't worry about it for now.  Later, if we need to, we can look at optimizing.

**Tentative/draft/work-in-progress***
```js
const addDays = (date, days) => {
    return new Date(date.getTime() + days * 86400000)
}

const initialDate = new Date(2021, 11, 7)
const modInviteSentDate = addDays(initialDate, 2)
const modInviteDeadline = addDays(modInviteSentDate, 2)
const modInviteAcceptDate = addDays(modInviteDeadline, 2)
const modReminder1 = addDays(modInviteAcceptDate, 2)
const modReminder2 = addDays(modReminder1, 2)
const modFinal = addDays(modReminder2, 2)
const candInviteSent = addDays(modFinal, 2)
const candInviteAccepted = addDays(candInviteSent, 2)
const candReminder = addDays(candInviteAccepted, 2)
const candFinal = addDays(candReminder, 2)
const undebate = addDays(candFinal, 2)
const election = addDays(undebate, 2)

const electionsData = {
    elections: [
        {
            _id: "mongoobjid",
            electionName: "U.S Presidential Election",
            organizationName: "United States Federal Government",
            electionDate: '2022-11-07T23:59:59.999Z',
            questions: {
               0:  {
                    text: "What is your favorite color?",
                    time: "30",
                },
                1:  {
                    text: "Do you have a pet?",
                    time: "60",
                },
                2:  {
                    text: "Should we try to fix income inequality?",
                    time: "90",
                },
            },
            script: {
               0:  {
                    text: "Welcome everyone. Our first question is: What is your favorite color?",
                },
                1:  {
                    text: "Thank you. Our next Question is: Do you have a pet?",
                },
                2:  {
                    text: "Great. And our last question is: Should we try to fix income inequality?",
                },
                3:  {
                    text: "Thanks everyone for watching this!",
                },
            },
            moderator: {
                name: "Bill Smith",
                email: "billsmith@gmail.com",
                message: "Please be a moderator",
                invitations: [ // derived data, list may be empty or not present
                    {    _id: string,
                        sentDate: modInviteSentDate,
                        responseDate: modInviteAcceptDate,
                        status: "Accepted"
                    },
                ],
                submissions: [ // derived data, list may be empty or not present
                    {   _id: "",
                        url "",
                        date: "",
                    },
                ],
            },
            candidates: {
                "61e76bbefeaa4a25840d85d0":
                      {
                          uniqueId: "61e76bbefeaa4a25840d85d0",
                          name: "Sarah Jones",
                          email: "sarahjones@mail.com",
                          office: "President of the U.S.",
                          region: "United States",
                          invitations: [ // derived data - list may be empty or not present
                              {
                                  _id: ""
                                  sentDate: candInviteSent,
                                  responseDate: candInviteAccepted,
                                  status: "Declined",
                                  parentId: "",
                              },
                          ],
                          submissions: [  // derived data - list may be empty or not present
                              {    _id: "",
                                  url: "",
                                  date: "",
                                  parentId: "",
                              },
                          },
                      },
                "61e76bfc8a82733d08f0cf12":
                    {
                        uniqueId: "61e76bfc8a82733d08f0cf12",
                        name: "Michael Jefferson",
                        email: "mikejeff@mail.com",
                        office: "President of the U.S.",
                        region: "United States",
                        invitations: [
                            text: "Hi Mike, please send answers",
                            sentDate: candInviteSent,
                            responseDate: candInviteAccepted,
                            status: "Accepted",
                        ],
                        submission: [
                            link: "",
                            date: "",
                        ],
                    },
             },
            timeline: {
                moderatorDeadlineReminderEmails: {
                    0: {
                           date: "2022-01-07T22:09:32.952Z", 
                           sent: true
                     },
                    1: {
                           date: "2022-01-07T22:09:32.952Z", 
                           sent: false
                     }
                 },
                moderatorSubmissionDeadline: {
                    0: {
                           date: "2022-01-07T22:09:32.952Z", 
                           sent: true
                     },
                 },
                candidateDeadlineReminderEmails: {
                    0: {
                           date: "2022-01-07T22:09:32.952Z", 
                           sent: true
                     },
                    1: {
                           date: "2022-01-07T22:09:32.952Z", 
                           sent: false
                     }
                 },
                candidateSubmissionDeadline: {
                    0: {
                           date: "2022-01-07T22:09:32.952Z", 
                           sent: true
                     }
                 },
                moderatorInviteDeadline: {
                    0: {
                           date: "2022-01-07T22:09:32.952Z", 
                           sent: true
                     },
                    1: {
                           date: "2022-01-07T22:09:32.952Z", 
                           sent: false
                     }
                 },
            },
            undebateDate: undebate,
        },
    ],
}

```
```js
electionMethods={
    upsert: (obj)=>{}, 
    areQuestionsLocked: ()=>{},
    createNew: ()=>{},
    sendInvite: ()=>{},
    sendCandidateInvites: ()={},
    ...
```
---
# Election Methods
## upsert(obj)
- **obj** - an object that only contains the portion of electionObj that needs to be changed.

When there is new input from the user, upsert is called to update the electionObj. It will be updated and cause a new version of electionOM to be generated, which will cause all components with it as a prop to rerender. Changes will also be accumulated and sent to the database in a timely manner.

### Example:
```
electionMethods.upsert({moderator: {email: 'new email address', {name: 'name'})

// or if the user deletes something:

electionMethods.upsert({moderator: {email: undefined, name:  undefined})

```
## areQuestionsLocked()
Returns true if Questions can not be changed - for example because invite has been sent to the moderator to record.

## createNew()
Create a new, empty electionObj and navigate to the Configure Election page #23 

## sendInvite()
email an invitation to the moderator of the electionObj

## sendCandidateInvites()
email invitations to the candidates in the electionObj.candidates



