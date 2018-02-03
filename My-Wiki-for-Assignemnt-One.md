With this project, I set out to do the following-

Plan:
1)	Create a general list of courses:
a.	Course Subjects: Computer Science (CS), Mathematics (MATH), Law (LW), English (ENGL)
b.	Course Numbers: 0-6999
c.	Course Descriptions: Short description (text) + image
i.	Prerequisites (text)
ii.	Course Hours (text)
iii.	Course Instructors (text)
iv.	Durations (text)
v.	Ratings (pictures of stars)
d.	Levels of Education: Undergraduate, Graduate, Doctoral
i.	If Undergraduate: 0 – 600;
ii.	If Graduate: 5000-5999;
iii.	If Doctoral: 6000-6999.
2)	Filter through course list based on:
a.	Levels of Education: 
i.	If undergraduate, show courses with numbers 0-600 only;
ii.	If graduate, show courses with numbers 5000-5999 only;
iii.	If professional, show courses with numbers 6000-6999 only.
b.	Course Subjects:
i.	ENGL
ii.	CS
iii.	MATH
iv.	LW
3)	Hyperlink each course to show the description and have an image of what’s going on
a.	Also, have an image for the professor/instructor

Course Descriptions
1)	Computer Science
a.	410
i.	Title: Java Programing II
ii.	Credit Hours: 3
iii.	Time: Monday, Wednesday 5:30-6:45p
iv.	Instructor:  + Picture
v.	Description: Coding in Java. Students will demonstrate efficiency in object-oriented programming and learn processing speeds for stacks, queues, and arrays.
vi.	Semester: Spring 2018
vii.	Pre-requisites: CS 400 – Java Programming I
b.	400
i.	Title: Java Programming I
ii.	Credit Hours: 3
iii.	Time: Monday, Wednesday 5:30-6:45p
iv.	Instructor: + Picture
v.	Description: Coding in Java. Students will learn proper syntax for coding in Java while creating elementary programs.
vi.	Semester: Fall 2017
vii.	Pre-requisites: None
c.	5521
i.	Title: Python/C++ Coding
ii.	Credit Hours: 3
iii.	Time: Monday, Wednesday 5:30-6:45p
iv.	Instructor: + image
v.	Description: Class will be split between coding in Python and coding in C++. Students have the option to intern for the final project for three companies.
vi.	Semester: Spring 2018
vii.	Pre-requisites: None
d.	6223
i.	Title: Research
ii.	Credit Hours: 5
iii.	Time: Friday 8-1p
iv.	Instructor: + image
v.	Description: Research for dissertation
vi.	Semester: Fall 2017, Spring 2018
vii.	Pre-requisites: Year 3 student
2)	Mathematics
a.	325
i.	Title: Elementary Differential Equations
ii.	Credit Hours: 3
iii.	Time: Monday, Wednesday 2:30-3:45p
iv.	Instructor: + image
v.	Description: Students will understand partial differentiation and complex roots.
vi.	Semester: Spring 2018
vii.	Pre-requisites: Calculus I
b.	300
i.	Title: Calculus I
ii.	Credit Hours: 5
iii.	Time: Monday, Wednesday, Friday 5-5:45p
iv.	Instructor: + image
v.	Description: Students will demonstrate understanding in limits, derivates, and integrals. Lab required. Times scheduled with GTAs. 
vi.	Semester: Fall 2017
vii.	Pre-requisites: None
c.	5551
i.	Title: Non-Euclidean Geometry
ii.	Credit Hours: 3
iii.	Time: Tuesday, Thursday 11-12:15p
iv.	Instructor: + Image
v.	Description: Möbius geometry, affine geometry, elliptic geometry, and hyperbolic geometry.
vi.	Semester: Spring 2018
vii.	Pre-requisites: None
3)	Law
a.	5671
i.	Title: Torts
ii.	Credit Hours: 3
iii.	Time: Monday 2:30-5:30p
iv.	Instructor: + image
v.	Description: Students will understand the fundamentals of law and torts.
vi.	Semester: Spring 2018
vii.	Pre-requisites: None
b.	6543
i.	Title: Research
ii.	Credit Hours: 5
iii.	Time: Friday 8-1p
iv.	Instructor: + image
v.	Description: Research for dissertation
vi.	Semester: Fall 2017, Spring 2018
vii.	Pre-requisites: Year 3 student
4)	English
a.	210
i.	Title: Introduction to Poetry
ii.	Credit Hours: 3
iii.	Time: Wednesday: 9-12p
iv.	Instructor: + image
v.	Description:  Students will demonstrate knowledge of poetry and literary elements and stylizing for various poem styles.
vi.	Semester: Fall 2017
vii.	Pre-requisites: English I
b.	6782
i.	Title: Creative Writing Seminar
ii.	Credit Hours: 5
iii.	Time: Monday, Wednesday 2-4:30p
iv.	Instructor: +image
v.	Description: Research for dissertation while teaching creative writing to undergraduates
vi.	Semester: Spring 2018
vii.	Pre-requisites: None

I ended up with 14 pages: home, course catalog, enroll, and 11 course description pages. I used a template from w3schools to help section off the data and kept their web signature at on the footer of each page to cite them properly for their help in this project.

My project has two functions: showCourses() and enroll()

showCourses() is used to show courses that are available based of user input for semester and education level
enroll() is used to display a "success" message along with the classes the user has selected to enroll in.

