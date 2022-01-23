## Business Context
- One group could have many users.
- One user could belongs to many groups
- The user model has one field called `groupIds`.

## Requirement 1: get a group with number of users

### Implementation 1.1
- send another number of user requests to get the number of users given a groupId in the group `service` layer.

### Implementation 1.2
- send another request to get the number of users given a groupId in the group `resolver` layer (field resolver)
- data loader is not very useful since not detail information of user is needed.

## Requirement 2: get many groups with number of users

### Implementation 1.1: n+1 promises
- use `Promise.all()` to send a lot of user count request in the group `service` layer
- good: code is easy to read, reuse and maintain
- bad: really poor performance when fetching a huge amount of groups - 2000 groups, 20000 users to avg `1s`

### Implementation 1.2: n+1 promises
- use `Promise.all()` to send a lot of user count request in the group `resolver` layer (field resolver)
- good: code is easy to read, reuse and maintain
- bad: 
  - really poor performance when fetching a huge amount of groups - 2000 groups, 20000 users to avg `1s`
  - assembling logic exist in `resolver` layer

### Implementation 2.1: 1 promise
- design a mongodb `aggregate` pipeline to get group details as well as it's corresponding user count the `service` layer
- good: improved performance - 2000 groups, 20000 users to avg `350ms`
- bad: design, read and reuse an aggregate pipeline is difficult

### Implementation 2.2: 1 promise
- design a mongodb `aggregate` pipeline to get group details as well as it's corresponding user count in the `resolver` layer
- good: improved performance - 2000 groups, 20000 users to avg `350ms`
- bad: 
  - design, read and reuse an aggregate pipeline is difficult
  - assembling loci exist in `resolver` layer

## Requirement 3: get a group with all users

### Implementation 1.1
- `service` layer

### Implementation 1.2
- `resolver` layer, `need to add another query in the field resolver to get group's userId`
- good: could use native data loader
- bad: assemble data in the resolver layer, rather than the service layer


## Requirement 4: get many groups with all users

### Implementation 1.1
- `service` layer with one query (aggregation optimized)


### Implementation 2.1
- `resolver` layer, `need to add another query in the field resolver to get group's userId`


## Conclusion
### Many Database Query vs Single Database Query
- `single query` wins in terms of performance, 
- `many query` wins in terms of usability.
### Assemble exterior field in Field Resolver vs Assemble exterior field in Service Layer 
- `Assemble in Field Resolver` wins in terms of flexibility (if client doesn't requires the field in request, it won't get fetched)
- `Assemble in Service Layer` wins nothing here...

## Recommendation
- fetch exterior field in the resolver layer using `field resolver` (which is the **native** graphql approach)
  - for **flexibility** to trigger data fetching
  - could utilize the data loader for performance improvement (not all use cases though)

- 

