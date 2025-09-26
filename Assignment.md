This is the equivalent of a Column in iSAMS.

Assignments are created against [[Course]]s in Canvas, and will be assigned into groups. They will have a Due Date, Name, Maximum score. 

The Due Date and Group Name are important and will be used for placement in iSAMS. These details need to match one Grading period on the provisioned Gradebook. If it matches more than one the sync will not be able to work out which group to place the column in.

The group name needs to be retrieved seperately, ideally in an API call, as it will be needed for placement. It is not included in the Assignment table so would need to look at a second table as well if fetching that way.
## Fields Needed
- Id
- State
- Context Id (course id)
- Name
- Maximum
- Grading Type
- Due Date
- Ungraded (check term)
## States
- Created
- Updated
- Deleted