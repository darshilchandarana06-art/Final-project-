# Final-project-
use practice;

create table departments (departmentid int primary key, departmentname varchar(100));

create table students (studentid int primary key, firstname varchar(100), lastname varchar(100), email varchar(100), birthdate date, enrollmentdate date);

create table courses (courseid int primary key, coursename varchar(100), departmentid int, credits int, foreign key (departmentid) references departments(departmentid));

create table instructors (instructorid int primary key, firstname varchar(100), lastname varchar(100), email varchar(100), departmentid int, salary decimal(10,2), foreign key (departmentid) references departments(departmentid));

create table enrollments (enrollmentid int primary key, studentid int, courseid int, enrollmentdate date, foreign key (studentid) references students(studentid), foreign key (courseid) references courses(courseid));

-- 2. insert data into departments

insert into departments values (1,'computer science'),(2,'mathematics');

-- 3. insert data into students

insert into students values (1,'john','doe','john.doe@email.com','2000-01-15','2022-08-01'),(2,'jane','smith','jane.smith@email.com','1999-05-25','2021-08-01');

-- 4. insert data into courses

insert into courses values (101,'introduction to sql',1,3),(102,'data structures',2,4);

-- 5. insert data into instructors

insert into instructors values (1,'alice','johnson','alice.johnson@univ.com',1,60000),(2,'bob','lee','bob.lee@univ.com',2,50000);

-- 6. insert data into enrollments

insert into enrollments values (1,1,101,'2022-08-01'),(2,2,102,'2021-08-01');

-- 7. display all tables

select * from students;
select * from courses;
select * from instructors;
select * from enrollments;
select * from departments;

-- 8. retrieve students who enrolled after 2022

select distinct s.* from students s join enrollments e on s.studentid=e.studentid where e.enrollmentdate>='2023-01-01';

-- 9. retrieve mathematics department courses with limit 5

select c.* from courses c join departments d on c.departmentid=d.departmentid where d.departmentname='mathematics' limit 5;

-- 10. count students in each course having more than 5 students

select courseid,count(studentid) as total_students from enrollments group by courseid having count(studentid)>5;

-- 11. find students enrolled in both courses

select s.* from students s join enrollments e on s.studentid=e.studentid join courses c on e.courseid=c.courseid where c.coursename in ('introduction to sql','data structures') group by s.studentid having count(distinct c.courseid)=2;

-- 12. find students enrolled in either course

select distinct s.* from students s join enrollments e on s.studentid=e.studentid join courses c on e.courseid=c.courseid where c.coursename in ('introduction to sql','data structures');

-- 13. calculate average credits of all courses

select avg(credits) as average_credits from courses;

-- 14. find maximum salary of instructors in computer science department

select max(i.salary) as maximum_salary from instructors i join departments d on i.departmentid=d.departmentid where d.departmentname='computer science';

-- 15. count students enrolled in each department

select d.departmentname,count(distinct e.studentid) as total_students from departments d left join courses c on d.departmentid=c.departmentid left join enrollments e on c.courseid=e.courseid group by d.departmentid,d.departmentname;

-- 16. inner join students and courses

select s.firstname,s.lastname,c.coursename from students s inner join enrollments e on s.studentid=e.studentid inner join courses c on e.courseid=c.courseid;

-- 17. left join all students and their courses

select s.firstname,s.lastname,c.coursename from students s left join enrollments e on s.studentid=e.studentid left join courses c on e.courseid=c.courseid;

-- 18. subquery students enrolled in courses with more than 10 students

select * from students where studentid in (select studentid from enrollments where courseid in (select courseid from enrollments group by courseid having count(studentid)>10));

-- 19. extract year from enrollment date

select studentid,year(enrollmentdate) as enrollment_year from enrollments;

-- 20. concatenate instructor first and last name

select concat(firstname,' ',lastname) as instructor_name from instructors;

-- 21. calculate running total of students enrolled

select enrollmentid,studentid,courseid,count(*) over(order by enrollmentdate,enrollmentid) as running_total from enrollments;

-- 22. label students as senior or junior

select studentid,case when timestampdiff(year,enrollmentdate,curdate())>4 then 'senior' else 'junior' end as student_status from enrollments;

-- 23. crud operations on students

insert into students values (3,'alex','brown','alex@email.com','2001-04-10','2023-08-01');
select * from students;
update students set firstname='alexander' where studentid=3;
delete from students where studentid=3;

-- 24. crud operations on courses

insert into courses values (103,'python',1,4);
select * from courses;
update courses set credits=5 where courseid=103;
delete from courses where courseid=103;

-- 25. crud operations on instructors

insert into instructors values (3,'david','smith','david@univ.com',1,55000);
select * from instructors;
update instructors set firstname='daniel' where instructorid=3;
delete from instructors where instructorid=3;

-- 26. crud operations on enrollments

insert into enrollments values (3,1,101,'2023-08-01');
select * from enrollments;
update enrollments set enrollmentdate='2023-09-01' where enrollmentid=3;
delete from enrollments where enrollmentid=3;

-- 27. crud operations on departments

insert into departments values (3,'physics');
select * from departments;
update departments set departmentname='chemistry' where departmentid=3;
delete from departments where departmentid=3;
