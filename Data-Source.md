For data source, you can edit it in `@/utils/Unify`, and change the way it convert under module `data` in `actions.js`

You can also change the `dummy.json` file and set `API_ENDPOINT` to `null` so that Organizer will fallback to local JSON file.

However, no matter what data source you implemented, you need to have following attributes for each course:

- UUID (unique)
- CourseTitle (shortname for the course)
- CourseName (name for the course)
- CreditHours (`minCredit-maxCredit`, must be integer)

You can also check the existing [`dummy.json`](https://github.com/V2grad/Organizer/blob/master/src/modules/data/dummy.json) file if you want an example. 