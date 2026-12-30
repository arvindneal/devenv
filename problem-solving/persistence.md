## hibernate what is N +1 query issue?
Hibernate N+1 Query Problem Explained

The N+1 query problem is one of the most common performance issues in Hibernate/JPA applications.

It happens when Hibernate executes:

1 query to fetch a list of parent entities.
N additional queries to fetch associated entities, one query for each parent.

For example, fetching 100 employees and their departments might result in 101 SQL queries instead of 1.

1. Example: Employee and Department

Consider two entities in a Spring Boot application.

Department Entity
@Entity
public class Department {

    @Id
    private Long id;

    private String name;
}

Employee Entity
@Entity
public class Employee {

    @Id
    private Long id;

    private String name;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id")
    private Department department;
}


Notice:

@ManyToOne(fetch = FetchType.LAZY)


This tells Hibernate not to immediately load the department when loading an employee.

2. How N+1 Happens

Consider this Spring Data JPA repository:

public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {
}


And the following service:

@Transactional(readOnly = true)
public void printEmployees() {

    List<Employee> employees =
            employeeRepository.findAll();

    for (Employee employee : employees) {

        System.out.println(
            employee.getDepartment().getName()
        );
    }
}

Step 1: Hibernate Executes One Query
SELECT *
FROM employee;


Suppose this returns 100 employees.

Step 2: Hibernate Loads Departments

When this line executes:

employee.getDepartment().getName()


Hibernate may execute:

SELECT *
FROM department
WHERE id = 1;


Then:

SELECT *
FROM department
WHERE id = 2;


And so on.

Result
Operation	Queries
Fetch 100 employees	1
Fetch 100 departments	Up to 100
Total	Up to 101

Important: If multiple employees share the same department, Hibernate's first-level persistence-context cache can reduce the additional queries.

The actual query count depends on the number of distinct departments not already loaded.

3. How to Fix the N+1 Problem

There are several approaches.

Solution 1: JOIN FETCH (Common Solution)

Use JPQL JOIN FETCH.

public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    @Query("""
        SELECT e
        FROM Employee e
        JOIN FETCH e.department
        """)
    List<Employee> findAllWithDepartments();
}


Hibernate generates SQL similar to:

SELECT
    e.id,
    e.name,
    e.department_id,
    d.id,
    d.name
FROM employee e
INNER JOIN department d
    ON e.department_id = d.id;

Result

Instead of 101 queries:

Only 1 SQL query.

If department is optional, prefer:

@Query("""
    SELECT e
    FROM Employee e
    LEFT JOIN FETCH e.department
    """)
List<Employee> findAllWithDepartments();


This preserves employees without departments.

Solution 2: @EntityGraph

Spring Data JPA supports @EntityGraph.

public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    @EntityGraph(attributePaths = {"department"})
    @Query("SELECT e FROM Employee e")
    List<Employee> findAllWithDepartments();
}


This instructs JPA to fetch departments along with employees.

For this simple relationship, Hibernate can typically load everything with one SQL query.

When should you use it?

@EntityGraph is useful when you want to:

Keep repository methods declarative.
Avoid writing explicit JOIN FETCH queries.
Define different fetch plans for different use cases.
Solution 3: Batch Fetching

Hibernate supports batch fetching.

In Spring Boot:

spring.jpa.properties.hibernate.default_batch_fetch_size=20


Instead of executing one query per department, Hibernate can load departments in batches.

For example:

SELECT *
FROM department
WHERE id IN (1, 2, 3, ..., 20);


For 100 distinct departments and a batch size of 20, the query count can drop approximately from:

101 queries → 6 queries

One employee query plus five department batch queries.

Batch fetching is especially useful for lazy associations that cannot conveniently be fetched with joins.

4. Does FetchType.EAGER Solve N+1?

No. This is a very important Hibernate concept.

Consider:

@ManyToOne(fetch = FetchType.EAGER)
private Department department;


Many developers assume EAGER means Hibernate will automatically use a SQL JOIN.

That assumption is incorrect.

EAGER means the association must be initialized as part of loading the entity. It does not guarantee how Hibernate retrieves it.

Depending on the query, Hibernate might execute:

SELECT * FROM employee;


Followed by:

SELECT * FROM department WHERE id = ?;


Repeated for each distinct department.

Therefore:

EAGER fetching does not guarantee protection against N+1 queries.

5. How to Detect N+1 in Spring Boot

Enable Hibernate SQL logging.

For Spring Boot 3.x applications:

spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.orm.jdbc.bind=TRACE

spring.jpa.properties.hibernate.generate_statistics=true


Then inspect the logs.

If you see:

SELECT * FROM employee;

SELECT * FROM department WHERE id = ?;

SELECT * FROM department WHERE id = ?;

SELECT * FROM department WHERE id = ?;


You may have an N+1 problem.

For more systematic detection, use:

Hibernate Statistics to measure executed statements.
Hypersistence Utils for additional Hibernate utilities.
datasource-proxy or P6Spy to inspect JDBC queries.
Integration tests that assert expected query counts.
6. Architect's Recommendation for Production Applications

For professional Spring Boot applications, I recommend:

Scenario	Recommended approach
Fetch parent with one required child association	JOIN FETCH
Different fetching needs across service methods	@EntityGraph
Multiple lazy associations	Batch fetching
Read-only REST API endpoints	DTO projections
Large paginated datasets	Pagination with carefully selected fetch strategies
Large one-to-many collections	Batch fetching or separate targeted queries
Important: Avoid blindly joining collections

Consider:

@OneToMany(mappedBy = "department")
private List<Employee> employees;


Fetching many departments together with their employees using a collection JOIN FETCH can multiply SQL result rows.

It can also cause pagination problems.

For large datasets, prefer paginating parent entities first and loading their associations separately.

7. One More Important Point: N+1 Is Not Limited to LAZY Loading

N+1 can occur with:

@OneToMany
@ManyToOne
@OneToOne


It can occur with both LAZY and EAGER fetching.

The underlying problem is how Hibernate executes queries to initialize associations, not simply which fetch type is configured.

Key Takeaway

As a Java/Spring Boot developer, remember these four principles:

Default to LAZY associations where appropriate.
Use JOIN FETCH or @EntityGraph when a use case needs related entities.
Use batch fetching for associations that are loaded lazily across many entities.
Measure actual SQL queries rather than assuming Hibernate optimizes them automatically.

The most important architectural principle:

Design your Hibernate fetching strategy around each application's use case, rather than relying entirely on entity-level fetch configurations.

This becomes particularly important in enterprise Spring Boot applications with complex entity relationships and high-volume REST APIs.
