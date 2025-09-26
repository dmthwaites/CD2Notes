These are the equivalent of Marks in iSAMS. [[Assignment]]s have many Marks, one for each Student against them that has a mark entered.

The Submission will have the Id for the [[User]] it is for, the Score, The Text Score, Submitted Date.

Submissions can not be deleted, just set to 0 or the score removed. The submission record itself is not deleted.

Submissions can have a [[Comment]] Connection, which provides access to the Comments attached to them.

Can be 
- entered
- not present
- late
- missing
- excused

Grading type can be (enter here) or Scored. If Scored it is handled differently by the sync logic.

## Fields Needed
- Id
- Status
- User Id
- Assignment Id
- Score
- Grading Type
## States
- Created
- Updated