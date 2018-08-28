* [Add a Google Analytics plugin for Dashboard tool pages](https://github.com/tl-its-umich-edu/student-dashboard-django/issues/52):
1. User visited the website using desktop: Active User Number changed from 0 to 1, showing 100% of user is using desktop and the location is in the US.
2. User clicked grade data: The active page changed from "/"(homepage) to "/grades/" and page views number increased. 
3. User went back to the homepage and clicked Files data: The chart was loaded; But Google Analytics' current Active Page did not change and was still "/" and page views number remained the same. Google analytics did not catch the activity of accessing Files data page;
3. User went back to the homepage and clicked File Access by Week: The chart was showed; Google Analytics' current Active Page did not change and was still "/" and page views number remained the same. Google analytics did not catch the activity of accessing Files data page;
4. User went back to the homepage and clicked grade data: The active page changed from "/"(homepage) to "/grades/"

Problems: Google analytics did not catch the activities of accessing "File Access by Week" page and "Files data" page