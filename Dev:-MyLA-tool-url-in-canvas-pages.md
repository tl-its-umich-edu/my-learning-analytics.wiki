# Adding MyLA tools links to Canvas
1. This is a separate process that add MyLA link to canvas via custom Javascript. The Java script can be embedded inside your institutions existing custom java script (if using) just copy/paste the code in in the file `MyLA-Canvas_Theme.js` between `$( document ).ready(function() {}` from this [repo](https://github.com/tl-its-umich-edu/my-learning-analytics-embed)
2. Change the `mylaToolId` variable in file `MyLA-Canvas_Theme.js` to your institution MyLA tool id for canvas instance test and prod as per LTI [configuration](https://github.com/tl-its-umich-edu/my-learning-analytics/wiki/Dev%7CDeploy:-Configuration-for-LTI-1.3) 
```
       if (hostname.includes("test")) {
			mylaToolId = 'Test_myla_tool_id'
		} else {
			mylaToolId = 'Prod_myla_tool_id'
		}
```
3. Currently links will be placed on `grades`, `assignment` and `files` page regardless if you have enabled or disabled corresponding views in MyLA. When student click on these link it will redirect to MyLA tool that is configured in the left navigation and after LTI Launch tool is shown.
   > **Note**: When Canvas supports intool Links LTI launch we will support adding view in MyLA to respective `grades/assignment/files` canvas pages
4. Students can only see the links in canvas. You need to become a student in the course to see the links in canvas. 
   > Note: We are working towards enabling the links to all the users in the course not just student. There is bug in script that students having more roles than ['user', 'student'] the links won't show up but they can always access the tool from left navigation.
