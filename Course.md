## Description
The course is the equivalent of a Class or Gradebook in iSAMS terminology. They are what the inbound sync is based around, the sync is run against all of the available courses or a list of ones to sync. 

They have an SISId which we set against them with the outbound sync. This comes partly from the Class code but is configurable. We store these details in the Curriculum schema, along with the date the course last synced successfully.

## Fields Needed
- Id
- Sis Id
## States
- Created
- Updated
- Deleted