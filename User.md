A user can be a system user, student or teacher. They are all the same entity in Canvas. Currently we get the SIS Id of the User where needed (on a [[Submission]] or [[Comment]]) and compare to lists we keep in iSAMS. There is a user table in Curriculum that has the SIS Ids and the school id if they're a student, or user code if they're a teacher.

SIS Ids are set by the outbound sync.

The SIS Ids are not stored with the User in CD2, we will need to look at Pseudonyms instead.

## Fields Needed
- Id
- Sis Id