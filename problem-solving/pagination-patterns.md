## pattern to  implement pagination
## any good book to learn advanced pagination patterns
Yes. For your Spring Boot 3.5.9 + Oracle + NamedParameterJdbcTemplate + Angular 21 enterprise application, I recommend three books to understand advanced pagination, database performance, and concurrent data changes.

Top 3 Books
1. SQL Performance Explained by Markus Winand ⭐ Best for your current requirement

My first recommendation.

This book explains how SQL indexing, sorting, and pagination work at the database level. Its free online edition is Use The Index, Luke!.

Topics include:

Offset vs. keyset (seek) pagination
Composite indexes
Efficient ORDER BY
Fetching the next page
SQL execution plans
Oracle-specific query optimization

Read these sections first:

Partial Results
Fetching the Next Page
Indexed ORDER BY
Multi-Column Indexes
Oracle Execution Plans

Free resources:

Use The Index, Luke!
Keyset Pagination Explained

This is particularly relevant to your RAS_RRR_WIP queries.

2. High-Performance Java Persistence by Vlad Mihalcea

Best for advanced Java database access and query optimization.

Topics include:

JDBC and database performance
JPA/Hibernate pagination
SQL query optimization
Database fetching strategies
Efficient handling of large result sets

Although many examples use Hibernate, the underlying SQL performance principles also apply to your NamedParameterJdbcTemplate implementation.

Recommended supplementary articles:

SQL Seek Method / Keyset Pagination
Keyset Pagination with Spring

These explain the actual SQL techniques and their integration into Spring applications.

3. Designing Data-Intensive Applications, Second Edition

Authors: Martin Kleppmann and Chris Riccomini

Best for enterprise architecture and concurrent data consistency.

The second edition was published in 2026.

Topics include:

Database consistency
Transaction isolation
Snapshot isolation
Concurrent modifications
Database indexes and storage engines
Scalability and distributed systems

This isn't specifically a pagination book. Its value is explaining why pagination behaves differently when records are being inserted, updated, or deleted concurrently.

Which Book Covers Your Requirements?
Topic	Best resource
Offset pagination	SQL Performance Explained
Keyset pagination	SQL Performance Explained
Composite cursors	SQL Performance Explained
Oracle SQL optimization	SQL Performance Explained
Spring Boot pagination	Vlad Mihalcea
JDBC performance	High-Performance Java Persistence
Concurrent inserts/deletes	Designing Data-Intensive Applications
Snapshot consistency	Designing Data-Intensive Applications
Slice<T> and Window<T>	Spring Data documentation
Enterprise API design	Combine all three

For Spring-specific scrolling APIs, also use the official Spring Data scrolling documentation.

Recommended Learning Order for You

Given your current batch-detail implementation, I'd follow this sequence:

Week 1: SQL fundamentals

B-tree indexes
Offset vs. keyset pagination
Composite sorting
Oracle execution plans

Week 2: Advanced pagination

Manual keyset pagination
SliceImpl<T>
Multiple sorting columns
Cursor encoding
Forward and backward navigation

Week 3: Enterprise concurrency

Concurrent inserts and deletes
Mutable sorting columns
Snapshot isolation
Optimistic locking
Pagination consistency tests

Week 4: Production implementation

NamedParameterJdbcTemplate
Dynamic filters
Cursor-based REST API
Angular infinite scrolling
Performance testing with 15,000+ records
My final recommendation

Start with SQL Performance Explained by Markus Winand.

For your particular use case, understanding how Oracle executes keyset queries is more valuable initially than learning additional Spring Data pagination interfaces.

Once you understand keyset SQL thoroughly, implementing it with NamedParameterJdbcTemplate and SliceImpl<T> becomes straightforward.

In Spring Boot 3.5.9, there are three common patterns for implementing pagination in REST APIs.

Offset-based pagination using Pageable
Slice-based pagination using Slice<T>
Cursor-based pagination (keyset pagination)

For your Spring Boot + Oracle + Angular application, I recommend starting with Pageable for standard data tables.

1. Offset-Based Pagination (Most Common)

Spring Data JPA provides built-in pagination support.

Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    Page<Employee> findByDepartment(
            String department,
            Pageable pageable);
}

Service
@Service
@RequiredArgsConstructor
public class EmployeeService {

    private final EmployeeRepository repository;

    public Page<Employee> getEmployees(
            int page,
            int size) {

        Pageable pageable = PageRequest.of(
                page,
                size,
                Sort.by("id").ascending()
        );

        return repository.findAll(pageable);
    }
}

Controller
@RestController
@RequestMapping("/api/employees")
@RequiredArgsConstructor
public class EmployeeController {

    private final EmployeeService service;

    @GetMapping
    public Page<Employee> getEmployees(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {

        return service.getEmployees(page, size);
    }
}

Request

GET /api/employees?page=0&size=20

Response
{
  "content": [
    {
      "id": 101,
      "name": "John"
    },
    {
      "id": 102,
      "name": "David"
    }
  ],
  "totalElements": 1500,
  "totalPages": 75,
  "size": 20,
  "number": 0,
  "first": true,
  "last": false
}


Advantages:

Supports page numbers.
Supports sorting.
Provides total record count.
Works well with Angular pagination controls.

Disadvantage: Large offsets can become expensive because the database must process skipped rows.

2. Slice-Based Pagination

Use Slice<T> when you don't need the total number of records.

public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    Slice<Employee> findByDepartment(
            String department,
            Pageable pageable);
}


Example:

Pageable pageable = PageRequest.of(0, 20);

Slice<Employee> employees =
        repository.findByDepartment("IT", pageable);

boolean hasNext = employees.hasNext();


Advantages:

Avoids the additional total-count query normally associated with Page<T>.
Useful for infinite scrolling and Load More functionality.

Disadvantage: Does not provide total pages or total records.

3. Cursor-Based Pagination (Recommended for Large Datasets)

Instead of using page numbers, use the last retrieved record's ID.

Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    List<Employee> findByIdGreaterThanOrderByIdAsc(
            Long lastId,
            Pageable pageable);
}

Service
public List<Employee> getEmployees(
        Long cursor,
        int size) {

    Pageable pageable = PageRequest.of(0, size);

    return repository
            .findByIdGreaterThanOrderByIdAsc(
                    cursor,
                    pageable
            );
}

Request

GET /api/employees?cursor=100&size=20

This retrieves up to 20 employees whose IDs are greater than 100.

Advantages:

Efficient for large datasets with an indexed cursor column.
Avoids expensive deep-offset queries.
Suitable for infinite scrolling.

Disadvantages:

Does not naturally support jumping to arbitrary page numbers.
Requires careful handling of sorting, filtering, and cursor values.
4. Comparison
Feature	Page	Slice	Cursor
Page numbers	Yes	Yes	No
Total records	Yes	No	No
Total pages	Yes	No	No
Infinite scrolling	Yes	Yes	Excellent
Large datasets	Moderate	Good	Excellent
Database count query	Usually	No	No
Implementation complexity	Low	Low	Medium
5. Recommended Enterprise Architecture

For your Spring Boot REST API, use this architecture:

Angular Table → REST Controller → Service → Spring Data Repository → Oracle Database

A production-ready implementation should include:

Pagination: page and size.
Sorting: sortBy and direction.
Filtering: Department, status, date range, etc.
Validation: Maximum page size, for example 100 records.
DTO mapping: Avoid exposing JPA entities directly.
Stable ordering: Always include a unique tie-breaker such as id.
Consistent response: Return records and pagination metadata in a defined API DTO.
Recommended API design

GET /api/employees?page=0&size=25&sortBy=name&direction=asc&status=ACTIVE

Return:

{
  "data": [],
  "pagination": {
    "page": 0,
    "size": 25,
    "totalElements": 1500,
    "totalPages": 60,
    "hasNext": true,
    "hasPrevious": false
  }
}

My recommendation

For your Spring Boot 3.5.9 + Oracle + Angular 21 stack:

Normal enterprise tables: Pageable + Page<T>
Infinite scrolling: Slice<T>
Very large datasets: Cursor-based pagination
Complex Oracle SQL queries: Spring JDBC with explicit pagination using Oracle OFFSET ... FETCH NEXT ... ROWS ONLY

One important architectural question: Are you implementing pagination using Spring Data JPA, JdbcTemplate, or native Oracle SQL queries?

The implementation pattern differs significantly depending on which persistence approach you're using.

## pagination for enterprise application
For an enterprise application using Spring Boot 3.5.9 + Oracle + Angular, I recommend implementing pagination using a reusable, server-side pagination architecture, rather than implementing pagination independently in every REST API.

The goal is to support:

Pagination across hundreds of REST endpoints.
Dynamic filtering and multi-column sorting.
Large Oracle datasets.
Consistent API responses.
Security and input validation.
Efficient database queries.
Reusable Angular table components.
1. Recommended Enterprise Pagination Patterns
Pattern	Recommended use
Offset pagination	Enterprise data tables with numbered pages
Keyset pagination	Large datasets and sequential navigation
Slice pagination	Infinite scrolling and Load More
Specification pattern	Dynamic filtering with Spring Data JPA
DTO pattern	Consistent API request and response contracts
Strategy pattern	Supporting multiple pagination mechanisms
Repository pattern	Separating database access from business logic

My recommendation: Use the Repository + Specification + DTO patterns as your foundation. Introduce the Strategy pattern only when different pagination implementations genuinely need to be interchangeable.

2. Recommended Architecture

For an enterprise application, I would organize the backend as follows:

com.company.application
│
├── common
│   ├── pagination
│   │   ├── PageRequestDto.java
│   │   ├── PageResponseDto.java
│   │   ├── SortRequestDto.java
│   │   └── PaginationUtils.java
│   │
│   ├── exception
│   │   └── GlobalExceptionHandler.java
│   │
│   └── validation
│
├── employee
│   ├── controller
│   │   └── EmployeeController.java
│   │
│   ├── service
│   │   └── EmployeeService.java
│   │
│   ├── repository
│   │   └── EmployeeRepository.java
│   │
│   ├── specification
│   │   └── EmployeeSpecification.java
│   │
│   └── dto
│       ├── EmployeeFilterDto.java
│       └── EmployeeDto.java


The common.pagination package can be reused by Employee, Orders, Customers, Transactions, and other modules.

3. Create a Reusable Pagination Request

Java 17 records are a good fit for immutable request DTOs.

public record PageRequestDto(
        int page,
        int size,
        String sortBy,
        Sort.Direction direction
) {
    public PageRequestDto {
        if (page < 0) {
            throw new IllegalArgumentException(
                "Page must be >= 0");
        }

        if (size < 1 || size > 100) {
            throw new IllegalArgumentException(
                "Page size must be between 1 and 100");
        }

        if (sortBy == null || sortBy.isBlank()) {
            sortBy = "id";
        }

        if (direction == null) {
            direction = Sort.Direction.ASC;
        }
    }
}


Enterprise considerations:

Set a maximum page size.
Define default sorting.
Validate requested sorting fields against an allowlist.
Use zero-based page numbers internally.
Reject invalid requests with HTTP 400.
4. Create a Generic Pagination Response

Avoid returning Spring Data's Page object directly as your public API contract.

Instead, create a generic response DTO.

public record PageResponseDto<T>(
        List<T> data,
        int page,
        int size,
        long totalElements,
        int totalPages,
        boolean hasNext,
        boolean hasPrevious
) {

    public static <T> PageResponseDto<T> from(
            Page<T> result) {

        return new PageResponseDto<>(
                result.getContent(),
                result.getNumber(),
                result.getSize(),
                result.getTotalElements(),
                result.getTotalPages(),
                result.hasNext(),
                result.hasPrevious()
        );
    }
}


Benefits:

Consistent responses across APIs.
Independence from Spring Data's serialization format.
Easier frontend integration.
Freedom to change persistence implementations.
Centralized pagination metadata.
5. Repository Pattern with Specifications

For dynamic filtering, use JpaSpecificationExecutor.

public interface EmployeeRepository
        extends JpaRepository<Employee, Long>,
                JpaSpecificationExecutor<Employee> {
}


Create reusable specifications:

public class EmployeeSpecification {

    public static Specification<Employee> hasStatus(
            String status) {

        return (root, query, cb) ->
                status == null
                    ? cb.conjunction()
                    : cb.equal(
                        root.get("status"),
                        status
                    );
    }

    public static Specification<Employee> hasDepartment(
            String department) {

        return (root, query, cb) ->
                department == null
                    ? cb.conjunction()
                    : cb.equal(
                        root.get("department"),
                        department
                    );
    }
}


Combine filters dynamically:

Specification<Employee> spec =
        Specification.where(
                EmployeeSpecification.hasStatus(status)
        ).and(
                EmployeeSpecification.hasDepartment(department)
        );


This is useful for enterprise search screens with multiple optional filters.

6. Service Layer Implementation
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class EmployeeService {

    private final EmployeeRepository repository;

    public PageResponseDto<EmployeeDto> search(
            String status,
            String department,
            PageRequestDto request) {

        Set<String> allowedSortFields =
                Set.of("id", "name", "createdDate");

        if (!allowedSortFields.contains(request.sortBy())) {
            throw new IllegalArgumentException(
                    "Unsupported sort field");
        }

        Pageable pageable = PageRequest.of(
                request.page(),
                request.size(),
                Sort.by(
                    request.direction(),
                    request.sortBy()
                ).and(Sort.by("id"))
        );

        Specification<Employee> spec =
                Specification.where(
                    EmployeeSpecification.hasStatus(status)
                ).and(
                    EmployeeSpecification.hasDepartment(department)
                );

        Page<EmployeeDto> result =
                repository.findAll(spec, pageable)
                          .map(EmployeeDto::fromEntity);

        return PageResponseDto.from(result);
    }
}


Here, EmployeeDto.fromEntity() represents your entity-to-DTO mapper.

Important: Ensure the final ordering is deterministic. If id is already the requested sort field, avoid appending it unnecessarily.

7. REST API Design

For simple pagination and filtering:

GET /api/employees?page=0&size=25&status=ACTIVE


For complex enterprise search requests, a POST-based search endpoint can be more practical:

POST /api/employees/search


Request:

{
  "pagination": {
    "page": 0,
    "size": 25
  },
  "sorting": [
    {
      "field": "createdDate",
      "direction": "DESC"
    }
  ],
  "filters": {
    "status": ["ACTIVE", "PENDING"],
    "department": "IT",
    "employeeName": "John"
  }
}


This is particularly useful when filters become complex, such as date ranges, multiple statuses, and combinations of search criteria.

The request structure is an API design choice. It requires corresponding request DTOs and validation in the controller.

8. Enterprise Performance Considerations

With Oracle, the most important consideration is choosing the right pagination strategy for the workload.

Requirement	Recommendation
1,000 to 20,000 records	Offset pagination is usually reasonable
Millions of records	Consider keyset pagination
User needs page 1, 2, 3	Offset pagination
Infinite scrolling	Keyset or Slice
Complex dynamic filtering	JPA Specification
Complex reporting SQL	JDBC or native SQL
Expensive total-count query	Slice or deferred count
Frequently changing data	Keyset with deterministic sorting

These record counts are guidelines, not hard thresholds. Query plans, indexes, filtering selectivity, and page depth matter more than total table size.

Important Oracle considerations

1. Index filtering and sorting columns

For example, if users frequently filter by status and sort by creation date, evaluate a composite index such as:

CREATE INDEX idx_employee_status_created
ON employees(status, created_date, id);


Validate its benefit with Oracle execution plans before adding it.

2. Avoid unnecessary count queries

Page<T> generally needs total-count information.

For expensive queries, use Slice<T> when totals are unnecessary.

3. Prevent unstable pagination

Always use deterministic ordering, preferably with a unique tie-breaker.

4. Apply authorization before pagination

Row-level access restrictions must be incorporated into the database query, not applied after retrieving a page.

Otherwise, users can receive incomplete pages and incorrect totals.

5. Protect against excessively large offsets

Set reasonable limits or switch to keyset pagination for deep sequential browsing.

9. What I Would Implement in a Large Enterprise Application

I would build a shared pagination framework with the following responsibilities:

Component	Responsibility
PageRequestDto	Common pagination parameters
SortRequestDto	Multiple sorting criteria
PageResponseDto<T>	Standard response contract
PaginationUtils	Validated Pageable construction
Specification<T>	Entity-specific dynamic filtering
Repository	Database query execution
Service	Business rules and DTO mapping
Controller	HTTP request handling
GlobalExceptionHandler	Consistent validation errors

I would not create a generic repository abstraction around Spring Data JPA unless there is a concrete requirement. Spring Data already provides most of that abstraction.

Final recommendation

For your Spring Boot 3.5.9 + Oracle + Angular 21 enterprise application:

Use a reusable pagination request/response contract, Spring Data Pageable, entity-specific Specifications, and server-side sorting/filtering.

For high-volume endpoints, add keyset pagination separately rather than forcing every endpoint to use the same mechanism.

One architectural distinction matters:

Do you want pagination as a reusable framework across all REST APIs, or are you looking for the best design pattern to implement pagination in a single API?

The first requires a shared API contract and infrastructure design; the second can be implemented much more simply.


## Slice pagination
Slice Pagination in Spring Boot 3.5.9

Slice<T> is a Spring Data pagination mechanism that retrieves a subset of records and determines whether another subset exists, without requiring a total-record-count query.

For your Spring Boot 3.5.9 + Oracle + Angular 21 enterprise application, Slice<T> is particularly useful for:

Infinite scrolling
Load More functionality
Large search-result tables
Activity logs and audit histories
Transaction listings where total counts aren't required
1. How Slice Pagination Works

Suppose your Oracle database contains 15,500 employees, and your application displays 20 records at a time.

When Angular requests:

GET /api/employees?page=0&size=20

Spring Data typically fetches 21 records internally:

First 20 records: returned to Angular.
Record 21: used to determine whether another slice exists.

The extra record is not included in the response.

If the extra record exists, hasNext() returns true.

Slice vs Page
Feature	Page<T>	Slice<T>
Returns records	Yes	Yes
Total record count	Yes	No
Total pages	Yes	No
hasNext()	Yes	Yes
hasPrevious()	Yes	Yes
Additional count query	Generally yes	No
Supports sorting	Yes	Yes
Supports page numbers	Yes	Yes
Deep-offset performance	Can degrade	Can degrade
Infinite scrolling	Supported	Recommended

Important: Slice<T> is not cursor pagination. By default, it still uses offset-based pagination.

2. Complete Spring Boot Implementation
Step 1: Repository

Use a repository method returning Slice<Employee>.

@Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    Slice<Employee> findByStatus(
            String status,
            Pageable pageable
    );
}


The return type is important.

Page<Employee> requests total-count information.
Slice<Employee> only needs to determine whether another slice exists.

For a derived query like this, Spring Data JPA handles the slice retrieval.

Step 2: Create a Generic Slice Response

For enterprise applications, I recommend defining your own API response contract.

public record SliceResponse<T>(
        List<T> data,
        int page,
        int size,
        boolean hasNext,
        boolean hasPrevious,
        boolean first,
        boolean last
) {

    public static <T> SliceResponse<T> from(
            Slice<T> slice) {

        return new SliceResponse<>(
                slice.getContent(),
                slice.getNumber(),
                slice.getSize(),
                slice.hasNext(),
                slice.hasPrevious(),
                slice.isFirst(),
                slice.isLast()
        );
    }
}


This response DTO is reusable across your enterprise REST APIs.

Step 3: Service Layer
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class EmployeeService {

    private final EmployeeRepository repository;

    public SliceResponse<EmployeeDto> getEmployees(
            String status,
            int page,
            int size) {

        if (page < 0 || size < 1 || size > 100) {
            throw new ResponseStatusException(
                    HttpStatus.BAD_REQUEST,
                    "Invalid pagination parameters");
        }

        Pageable pageable = PageRequest.of(
                page,
                size,
                Sort.by(
                    Sort.Order.desc("createdDate"),
                    Sort.Order.desc("id")
                )
        );

        Slice<EmployeeDto> employees =
                repository.findByStatus(status, pageable)
                          .map(EmployeeDto::fromEntity);

        return SliceResponse.from(employees);
    }
}


Notice two important design decisions:

1. Stable sorting

Sort.by(
    Sort.Order.desc("createdDate"),
    Sort.Order.desc("id")
)


Using id as a secondary sort column ensures deterministic ordering when multiple employees have the same creation date.

2. Maximum page size

The service limits the page size to 100, preventing requests for excessively large datasets.

Step 4: Controller
@RestController
@RequestMapping("/api/employees")
@RequiredArgsConstructor
public class EmployeeController {

    private final EmployeeService service;

    @GetMapping
    public SliceResponse<EmployeeDto> getEmployees(
            @RequestParam String status,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {

        return service.getEmployees(
                status,
                page,
                size
        );
    }
}

API Request

GET /api/employees?status=ACTIVE&page=0&size=20

API Response
{
  "data": [
    {
      "id": 101,
      "name": "John"
    },
    {
      "id": 102,
      "name": "David"
    }
  ],
  "page": 0,
  "size": 20,
  "hasNext": true,
  "hasPrevious": false,
  "first": true,
  "last": false
}


The example shows only two records for brevity. An actual full slice would contain 20.

3. Angular 21 Integration

For Angular, the recommended approach is to maintain:

Current page number
Loaded records
Loading status
Whether another slice exists
Angular Service
export interface SliceResponse<T> {
  data: T[];
  page: number;
  size: number;
  hasNext: boolean;
  hasPrevious: boolean;
  first: boolean;
  last: boolean;
}

@Injectable({ providedIn: 'root' })
export class EmployeeService {

  private http = inject(HttpClient);

  getEmployees(page: number, size: number) {
    return this.http.get<SliceResponse<Employee>>(
      '/api/employees',
      {
        params: {
          status: 'ACTIVE',
          page,
          size
        }
      }
    );
  }
}

Angular Component Using Signals
@Component({
  selector: 'app-employees',
  templateUrl: './employees.html'
})
export class EmployeesComponent {

  private employeeService = inject(EmployeeService);

  employees = signal<Employee[]>([]);
  page = signal(0);
  hasNext = signal(true);
  loading = signal(false);

  loadMore() {

    if (this.loading() || !this.hasNext()) {
      return;
    }

    this.loading.set(true);

    this.employeeService
      .getEmployees(this.page(), 20)
      .subscribe({
        next: response => {

          this.employees.update(current => [
            ...current,
            ...response.data
          ]);

          this.hasNext.set(response.hasNext);

          this.page.update(page => page + 1);
        },

        error: error => {
          console.error(error);
          this.loading.set(false);
        },

        complete: () => {
          this.loading.set(false);
        }
      });
  }
}

Angular Template
@for (employee of employees(); track employee.id) {
  <div>
    {{ employee.name }}
  </div>
}

@if (hasNext()) {
  <button
    type="button"
    [disabled]="loading()"
    (click)="loadMore()">

    {{ loading() ? 'Loading...' : 'Load More' }}

  </button>
}


For production, use finalize() to reset the loading state on both success and error, and reset the page and records when filters or sorting change.

4. How Slice Pagination Works in Oracle

Consider this SQL query:

SELECT
    employee_id,
    employee_name,
    created_date
FROM employees
WHERE status = 'ACTIVE'
ORDER BY created_date DESC, employee_id DESC
OFFSET 0 ROWS
FETCH NEXT 21 ROWS ONLY;


For a requested page size of 20, this illustrates the typical Slice retrieval strategy.

The database retrieves up to 21 rows.

Spring Data uses the additional row to determine whether more results exist.

For the second slice:

SELECT
    employee_id,
    employee_name,
    created_date
FROM employees
WHERE status = 'ACTIVE'
ORDER BY created_date DESC, employee_id DESC
OFFSET 20 ROWS
FETCH NEXT 21 ROWS ONLY;


The exact SQL generated by Hibernate depends on its Oracle dialect and query configuration.

Important performance consideration

Even though Slice avoids a count query, Oracle must still process the offset.

For example:

OFFSET 100000 ROWS
FETCH NEXT 21 ROWS ONLY


This can become expensive.

Slice improves count-query overhead, but does not eliminate deep-offset pagination costs.

5. Enterprise Design Considerations

For an enterprise application, consider the following:

Concern	Recommended approach
API response	Generic SliceResponse<T>
Database queries	Spring Data JPA
Filtering	Repository methods or Specifications
Sorting	Stable ordering with unique ID
Validation	Bean Validation and maximum page size
Angular state	Signals
Infinite scrolling	Slice pagination
Very large datasets	Keyset pagination
Security	Apply authorization filters in database queries
Changing records	Consider cursor pagination or snapshot consistency
One subtle issue: concurrent updates

Suppose the user loads the first 20 records.

Before requesting the next slice, another user inserts a new record at the beginning of the sorted results.

Because Slice normally uses offsets, the second request may contain a duplicate record.

Similarly, deletions can cause records to be skipped.

Stable sorting alone does not solve this problem.

For frequently changing datasets, keyset pagination is generally more reliable.

6. When Should an Enterprise Application Use Slice?

My recommendation depends on the UI requirement.

UI requirement	Best choice
Table with page numbers and total pages	Page<T>
Table with Next/Previous only	Slice<T>
Load More button	Slice<T>
Infinite scrolling	Slice<T> or keyset
Audit logs containing millions of records	Keyset pagination
Transaction history with frequent inserts	Keyset pagination
Search results without total count	Slice<T>
Final Recommendation

For your Spring Boot 3.5.9 + Oracle + Angular 21 enterprise application:

Use Slice<T> when users navigate sequentially and don't require total-record counts.

However, if you're designing a reusable pagination framework for enterprise applications, I would support three strategies:

Page<T>: Numbered pagination with totals.
Slice<T>: Sequential pagination without totals.
Keyset pagination: High-performance sequential navigation through large or frequently changing datasets.

The most important distinction is that Slice pagination and keyset pagination are not the same thing. Slice avoids count queries, while keyset pagination avoids large offsets.


## import and dependency for Slice
For Spring Boot 3.5.9, import Slice from Spring Data:

import org.springframework.data.domain.Slice;


Other commonly used pagination imports:

import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.data.domain.Page;


Maven dependency (if not already included):

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>


Example:

Slice<Employee> findByStatus(String status, Pageable pageable);


Slice<T> belongs to the Spring Data Commons library, which is included transitively through spring-boot-starter-data-jpa.

## strategy for handling One subtle issue: concurrent updates
Strategies for Handling Concurrent Updates During Pagination

For your Spring Boot 3.5.9 + Oracle + Angular 21 enterprise application, concurrent inserts, updates, and deletes can cause duplicate or missing records during pagination.

There are several strategies to address this. The right choice depends on whether your application requires real-time data, consistent pagination, or both.

1. Understand the Problem

Suppose your application uses Slice<T> with a page size of 5.

Initially, the database contains:

Position	Employee ID
1	100
2	99
3	98
4	97
5	96
6	95
7	94

The user requests:

GET /api/employees?page=0&size=5

Response:

100, 99, 98, 97, 96

Before the next request, another user inserts employee 101.

The database now contains:

101, 100, 99, 98, 97, 96, 95, 94

The user requests:

GET /api/employees?page=1&size=5

Because offset pagination skips the first five records, the response starts with:

96, 95, 94

Employee 96 appears twice.

Similarly, deleting a record before the current offset can cause another record to be skipped.

2. Enterprise Strategies
Strategy	Handles inserts	Handles deletes	Handles updates	Complexity
Offset + stable sorting	No	No	Partially	Low
Cursor/keyset pagination	Yes*	Yes*	Partially	Medium
Snapshot pagination	Yes	Yes	Yes	High
Client-side deduplication	Hides duplicates	No	No	Low
Refresh on data changes	Resets results	Resets results	Resets results	Medium

Keyset pagination prevents offset-shifting problems, but changes to sorting fields can still cause records to move between pages.

Strategy 1: Keyset Pagination (Recommended)

Instead of tracking page numbers, track the last record returned.

For example:

First request:

GET /api/employees?limit=5

Response:

{
  "data": [
    {"id": 100},
    {"id": 99},
    {"id": 98},
    {"id": 97},
    {"id": 96}
  ],
  "nextCursor": 96,
  "hasNext": true
}


Next request:

GET /api/employees?cursor=96&limit=5

The database retrieves records with IDs smaller than 96.

Spring Boot Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    List<Employee> findByIdLessThanOrderByIdDesc(
            Long cursor,
            Pageable pageable
    );
}

Service
@Service
@RequiredArgsConstructor
public class EmployeeService {

    private final EmployeeRepository repository;

    @Transactional(readOnly = true)
    public CursorResponse<EmployeeDto> getEmployees(
            Long cursor,
            int size) {

        if (size < 1 || size > 100) {
            throw new IllegalArgumentException(
                    "Size must be between 1 and 100");
        }

        Pageable pageable = PageRequest.of(
                0,
                size + 1
        );

        List<Employee> records;

        if (cursor == null) {
            records = repository.findAllByOrderByIdDesc(
                    pageable
            );
        } else {
            records =
                    repository.findByIdLessThanOrderByIdDesc(
                            cursor,
                            pageable
                    );
        }

        boolean hasNext = records.size() > size;

        List<Employee> pageRecords = records.stream()
                .limit(size)
                .toList();

        Long nextCursor = hasNext
                ? pageRecords.get(pageRecords.size() - 1).getId()
                : null;

        return new CursorResponse<>(
                pageRecords.stream()
                        .map(EmployeeDto::fromEntity)
                        .toList(),
                nextCursor,
                hasNext
        );
    }
}


The repository also needs:

List<Employee> findAllByOrderByIdDesc(Pageable pageable);


Response DTO:

public record CursorResponse<T>(
        List<T> data,
        Long nextCursor,
        boolean hasNext
) {}

Why this works

Suppose employee 101 is inserted after the first request.

The next request still uses:

WHERE id < 96

Therefore, employee 96 will not be retrieved again.

Important limitation: This example assumes IDs are unique, immutable, and suitable for the desired ordering. If you sort by createdDate, use a composite cursor containing both createdDate and id.

3. Strategy 2: Snapshot Pagination

Sometimes keyset pagination is not enough.

Consider an enterprise application where users review financial transactions.

The user expects the dataset to remain consistent throughout navigation, even when other users modify records.

In this situation, consider snapshot pagination.

Oracle Flashback Query

Oracle supports querying historical data using AS OF SCN.

For example:

SELECT DBMS_FLASHBACK.GET_SYSTEM_CHANGE_NUMBER
FROM dual;


Capture the SCN when pagination starts.

Then use the same SCN for subsequent requests:

SELECT
    employee_id,
    employee_name,
    status
FROM employees AS OF SCN :snapshotScn
ORDER BY employee_id DESC
OFFSET :offset ROWS
FETCH NEXT :pageSize ROWS ONLY;

Benefits
Prevents duplicates caused by concurrent inserts.
Prevents missing records caused by concurrent deletes.
Preserves the historical values of updated records.
Supports consistent numbered pagination.
Limitations
Depends on Oracle undo retention.
Long-lived snapshots may fail with ORA-01555.
Requires careful SCN handling and authorization.
Snapshot consistency does not eliminate deep-offset performance costs.

For financial reconciliation or audit workflows, snapshot pagination can be valuable.

For ordinary employee listings, it is often unnecessary.

4. Strategy 3: Client-Side Deduplication

For Angular infinite scrolling, you can also prevent duplicate records from appearing in the UI.

this.employees.update(current => {
  const existingIds = new Set(
    current.map(employee => employee.id)
  );

  const newEmployees = response.data.filter(
    employee => !existingIds.has(employee.id)
  );

  return [...current, ...newEmployees];
});


This prevents duplicate IDs from appearing in the rendered list.

However, it does not solve the underlying pagination consistency problem.

For example, if records are deleted before the current offset, some records may still be skipped.

Use this as a defensive UI measure, not as the primary pagination strategy.

5. Strategy 4: Refresh on Data Changes

For frequently changing enterprise tables, another practical strategy is to restart pagination when users explicitly refresh or change filters.

In Angular:

refreshEmployees() {
  this.employees.set([]);
  this.page.set(0);
  this.hasNext.set(true);

  this.loadMore();
}


Use this when:

The user changes sorting.
The user applies filters.
The user clicks Refresh.
The application receives a data-change notification.

For enterprise tables, I generally recommend explicit refresh with a "New data available" indicator, rather than automatically resetting the table while the user is reviewing records.

6. What About Optimistic Locking?

Spring Boot applications frequently use JPA optimistic locking:

@Entity
public class Employee {

    @Id
    private Long id;

    @Version
    private Long version;

    private String name;
}


This protects against conflicting updates to the same entity.

However:

@Version does not solve pagination inconsistencies.

It detects conflicting entity updates, not changes in the relative positions of records across pagination requests.

Use optimistic locking for editing records, and keyset or snapshot pagination for navigation consistency.

7. My Recommended Enterprise Architecture

For your Spring Boot + Oracle + Angular application, I would choose the strategy based on the business workflow.

Application feature	Recommended strategy
Employee directory	Keyset pagination
Audit logs	Keyset pagination
Transaction history	Keyset pagination
Approval/rejection queue	Keyset + refresh + optimistic locking
Financial reconciliation	Snapshot pagination
Reports requiring fixed results	Snapshot pagination
Angular infinite scrolling	Keyset + client deduplication
Numbered table pagination	Offset + refresh, or snapshot if consistency is mandatory
One additional enterprise concern: authorization

For approval queues, records can disappear because another user approves them or because the current user's permissions change.

Even with snapshot pagination, authorization should be evaluated against current access rules where required.

A historical snapshot must never become a way to access records that the user is no longer authorized to view.

Final Recommendation

For most enterprise REST APIs, I recommend:

Keyset pagination to prevent offset-shifting problems.
Stable sorting using a unique tie-breaker.
Optimistic locking for concurrent record modifications.
Client-side deduplication as an additional safeguard.
Explicit refresh when underlying data changes.
Snapshot pagination only when a consistent historical dataset is a business requirement.
Important architectural distinction

There are two different consistency requirements:

A. Navigation consistency: Prevent duplicates and skipped records while moving through results.

B. Snapshot consistency: Ensure the entire result set reflects the database at one specific point in time.

Keyset pagination primarily addresses A.

Oracle Flashback Query can address B.

For an enterprise application with frequently changing approval queues, transaction records, or large tables, deciding which guarantee is required should come before choosing Page, Slice, or cursor pagination.

## Snapshot based approach
The error in your screenshot is:

ORA-00904: "DBMS_FLASHBACK"."GET_SYSTEM_CHANGE_NUMBER": invalid identifier


This occurs because Oracle cannot resolve the function in your SQL statement.

The likely causes are:

Your database user does not have EXECUTE permission on DBMS_FLASHBACK.
The package is unavailable or inaccessible in your database environment.
1. Recommended Solution: Use DBMS_FLASHBACK.GET_SYSTEM_CHANGE_NUMBER

Your SQL syntax is valid:

SELECT DBMS_FLASHBACK.GET_SYSTEM_CHANGE_NUMBER
FROM dual;


If the issue is permissions, your DBA can grant access:

GRANT EXECUTE ON SYS.DBMS_FLASHBACK TO your_app_user;


Note: Don't grant this privilege automatically in production. Have your DBA review whether the application requires it.

2. Alternative: Use V$DATABASE

Oracle also exposes the current SCN through a dynamic performance view:

SELECT CURRENT_SCN
FROM V$DATABASE;


This may require additional privileges:

GRANT SELECT ON SYS.V_$DATABASE TO your_app_user;

3. Check Your Current Permissions

Execute:

SELECT owner, table_name, privilege
FROM all_tab_privs
WHERE table_name = 'DBMS_FLASHBACK'
  AND privilege = 'EXECUTE';


If no applicable grant appears, your user may lack the required permission.

You can also check:

SELECT owner, object_name, object_type, status
FROM all_objects
WHERE object_name = 'DBMS_FLASHBACK';

4. Using SCN for Enterprise Pagination

Once you obtain an SCN, you can use Oracle Flashback Query to maintain a consistent dataset across pagination requests.

For example:

First request:

SELECT employee_id, employee_name
FROM employees AS OF SCN :scn
ORDER BY employee_id
OFFSET 0 ROWS
FETCH NEXT 20 ROWS ONLY;


Second request:

SELECT employee_id, employee_name
FROM employees AS OF SCN :scn
ORDER BY employee_id
OFFSET 20 ROWS
FETCH NEXT 20 ROWS ONLY;


Both requests must use the same SCN.

This prevents concurrent inserts, updates, and deletes from changing the logical dataset being paginated, provided Oracle can still reconstruct that historical snapshot from undo.

My Recommendation

For your Spring Boot 3.5.9 + Oracle enterprise application:

First, try:

SELECT CURRENT_SCN FROM V$DATABASE;


If that also fails due to permissions, ask your DBA about the appropriate privilege.

One question: Are you using an Oracle database with DBA privileges, or a restricted application schema?

That determines the safest way to retrieve an SCN for snapshot pagination.


## given permssion issue, i want tak key-set pagination approach with slice
Given the Oracle permission restrictions you encountered with DBMS_FLASHBACK, V$DATABASE, and AS OF SCN, I recommend Keyset Pagination + Spring Data Slice<T> for your Spring Boot 3.5.9 enterprise application.

This approach:

Requires no Oracle Flashback privileges.
Avoids expensive OFFSET operations.
Avoids additional COUNT(*) queries.
Handles concurrent inserts and deletes better than offset pagination.
Works well with Angular infinite scrolling and Load More.
Supports server-side filtering and sorting.
1. Architecture

Use the following flow:

Angular 21 → REST Controller → Service → Spring Data JPA Repository → Oracle

The important distinction is:

Keyset pagination determines which records come next.
Slice<T> represents the returned records and whether another slice exists.

We can combine both without using PageRequest offsets.

2. Repository Implementation

Assume your entity has a unique, immutable numeric ID.

@Entity
@Table(name = "RAS_RRR_WIP", schema = "RAS")
public class RrrWip {

    @Id
    @Column(name = "ID")
    private Long id;

    // Other fields and getters
}


Here, ID is an assumed column. Replace it with the actual primary key of RAS.RAS_RRR_WIP.

Create the repository:

public interface RrrWipRepository
        extends JpaRepository<RrrWip, Long> {

    List<RrrWip> findAllByOrderByIdDesc(
            Pageable pageable
    );

    List<RrrWip> findByIdLessThanOrderByIdDesc(
            Long cursor,
            Pageable pageable
    );
}


Why return List<T> instead of Slice<T>?

We will explicitly fetch size + 1 records and construct a SliceImpl<T> ourselves.

This gives us control over keyset pagination without accidentally introducing offset-based navigation.

3. Service Implementation Using SliceImpl
import org.springframework.data.domain.*;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class RrrWipService {

    private final RrrWipRepository repository;

    public RrrWipService(RrrWipRepository repository) {
        this.repository = repository;
    }

    @Transactional(readOnly = true)
    public Slice<RrrWip> getRecords(
            Long cursor,
            int size) {

        if (size < 1 || size > 100) {
            throw new IllegalArgumentException(
                    "Size must be between 1 and 100");
        }

        Pageable pageable = PageRequest.of(0, size + 1);

        List<RrrWip> records;

        if (cursor == null) {
            records = repository
                    .findAllByOrderByIdDesc(pageable);
        } else {
            records = repository
                    .findByIdLessThanOrderByIdDesc(
                            cursor,
                            pageable
                    );
        }

        boolean hasNext = records.size() > size;

        List<RrrWip> content = records.stream()
                .limit(size)
                .toList();

        return new SliceImpl<>(
                content,
                PageRequest.of(0, size),
                hasNext
        );
    }
}

How it works

For a requested page size of 20:

Fetch up to 21 records.
Return the first 20.
If record 21 exists, set hasNext = true.
Use the last returned record's ID as the cursor for the next request.

Important: SliceImpl is being used as a result container. Its page number remains zero, so do not use its getNumber() or hasPrevious() as meaningful navigation metadata in this implementation.

4. Create a Cursor-Based Response DTO

For enterprise applications, don't expose SliceImpl directly.

public record CursorSliceResponse<T>(
        List<T> data,
        Long nextCursor,
        boolean hasNext,
        int size
) {}


Convert the Slice into your API response:

public CursorSliceResponse<RrrWipDto> getRecordsResponse(
        Long cursor,
        int size) {

    Slice<RrrWip> slice = getRecords(cursor, size);

    List<RrrWip> records = slice.getContent();

    Long nextCursor = slice.hasNext()
            ? records.get(records.size() - 1).getId()
            : null;

    return new CursorSliceResponse<>(
            records.stream()
                    .map(RrrWipDto::fromEntity)
                    .toList(),
            nextCursor,
            slice.hasNext(),
            size
    );
}


This assumes RrrWipDto.fromEntity() is your entity-to-DTO mapper.

5. REST Controller
@RestController
@RequestMapping("/api/rrr-wip")
public class RrrWipController {

    private final RrrWipService service;

    public RrrWipController(RrrWipService service) {
        this.service = service;
    }

    @GetMapping
    public CursorSliceResponse<RrrWipDto> getRecords(
            @RequestParam(required = false) Long cursor,
            @RequestParam(defaultValue = "20") int size) {

        return service.getRecordsResponse(cursor, size);
    }
}

First Request

GET /api/rrr-wip?size=3

Response:

{
  "data": [
    {"id": 105},
    {"id": 104},
    {"id": 103}
  ],
  "nextCursor": 103,
  "hasNext": true,
  "size": 3
}

Second Request

GET /api/rrr-wip?cursor=103&size=3

Response:

{
  "data": [
    {"id": 102},
    {"id": 101},
    {"id": 100}
  ],
  "nextCursor": 100,
  "hasNext": true,
  "size": 3
}


Notice that we never send a page number.

6. SQL Executed Against Oracle

Conceptually, the first query becomes:

SELECT *
FROM RAS.RAS_RRR_WIP
ORDER BY ID DESC
FETCH FIRST 21 ROWS ONLY;


The second query becomes:

SELECT *
FROM RAS.RAS_RRR_WIP
WHERE ID < :cursor
ORDER BY ID DESC
FETCH FIRST 21 ROWS ONLY;


The exact SQL generated by Hibernate may differ.

Performance

With an appropriate index on ID, Oracle can efficiently navigate through the records without skipping increasingly large offsets.

7. Handling Concurrent Updates

Suppose your initial records are:

ID	Status
105	PENDING
104	PENDING
103	PENDING
102	PENDING
101	PENDING

The user loads the first three records:

105, 104, 103

Now another user inserts record 106.

The database contains:

106, 105, 104, 103, 102, 101

Your next request uses:

WHERE ID < 103


The response is:

102, 101

No duplicate caused by the insertion.

However, keyset pagination does not provide snapshot consistency.

For example:

Records deleted before retrieval will not appear.
Changes to filter values can cause records to enter or leave the result set.
Changes to sorting columns can cause duplicates or omissions.

For enterprise approval queues, combine keyset pagination with optimistic locking for updates and explicit refresh when users need current data.

8. Supporting Multiple Sorting Columns

This is where enterprise keyset pagination becomes more interesting.

Suppose users sort by:

ORDER BY CREATED_DATE DESC, ID DESC


You must include both columns in the cursor.

The next query becomes:

SELECT *
FROM RAS.RAS_RRR_WIP
WHERE
    CREATED_DATE < :lastCreatedDate
    OR (
        CREATED_DATE = :lastCreatedDate
        AND ID < :lastId
    )
ORDER BY CREATED_DATE DESC, ID DESC
FETCH FIRST 21 ROWS ONLY;


The cursor must contain:

{
  "createdDate": "2026-12-28T10:30:00",
  "id": 103
}


This assumes CREATED_DATE is non-null and both sort columns are ordered descending.

For production, I recommend using an opaque, Base64URL-encoded cursor containing the sort values, filter identity, and cursor version, with integrity protection if clients must not modify it.

9. Enterprise Recommendations
Requirement	Recommendation
Pagination mechanism	Keyset
Spring Data result type	Slice<T>
Implementation	SliceImpl<T>
Query execution	JPA repository
Cursor	Last returned sort key
Multiple sorting columns	Composite cursor
Dynamic filters	Criteria API or Specifications
Total record count	Omit unless explicitly required
Angular navigation	Load More / Infinite Scroll
Concurrent inserts	Keyset
Concurrent modifications	Optimistic locking
Database privileges	Ordinary SELECT access
Important limitation

For arbitrary sorting, dynamic filters, and multiple joined tables, derived repository methods quickly become difficult to maintain.

In those cases, I recommend using Spring Data JPA Specifications or Criteria API to build the keyset predicate dynamically.

Also consider Spring Data's built-in Window<T> and ScrollPosition APIs if you want framework-managed keyset scrolling rather than manually constructing SliceImpl.

My Recommendation for Your Application

Since you're working with Spring Boot 3.5.9, Oracle, and enterprise data tables, I would implement:

A reusable CursorSliceResponse<T>.
Entity-specific repository queries.
A composite cursor for multi-column sorting.
Server-side filtering.
A maximum page size of 100.
An Angular component that retains the cursor between requests.

One important point: Spring Data also provides a more specialized API for this exact problem:

import org.springframework.data.domain.Window;
import org.springframework.data.domain.ScrollPosition;
import org.springframework.data.domain.KeysetScrollPosition;


For a new enterprise implementation, I would seriously consider Window<T> + KeysetScrollPosition instead of manually combining Slice<T> and keyset queries.

Slice<T> is designed around page-oriented navigation, while Window<T> is specifically designed for scrolling, including keyset-based scrolling.

## explain Window<t> + KeysetScrollPosition</t>
Spring Data JPA: Window<T> + KeysetScrollPosition

For your Spring Boot 3.5.9 + Oracle enterprise application, Window<T> and KeysetScrollPosition provide a framework-supported way to implement keyset pagination without manually writing cursor comparison queries.

This is particularly useful because you encountered Oracle permission restrictions with Flashback Query.

1. What are Window<T> and KeysetScrollPosition?

Spring Data provides a scrolling API with three important components:

Component	Responsibility
Window<T>	Holds a batch of records and scrolling metadata
ScrollPosition	Represents where scrolling should begin or continue
KeysetScrollPosition	Stores the sorting-key values needed to retrieve the next batch
Limit	Specifies the maximum number of records to retrieve

Think of it this way:

Page<T>: Give me page 5.
Slice<T>: Give me page 5 and tell me whether page 6 exists.
Window<T>: Give me the next 20 records after my current position.
Important distinction

Window<T> does not automatically mean keyset pagination.

Spring Data supports both:

Offset-based scrolling
Keyset-based scrolling

The supplied ScrollPosition determines which approach is used.

2. How Keyset Scrolling Works

Suppose your Oracle table contains these records, ordered by ID descending:

ID	Employee
110	John
109	David
108	Smith
107	Robert
106	James
105	Michael
104	Peter

Assume the requested window size is 3.

First request

Spring Data returns:

ID	Employee
110	John
109	David
108	Smith

The keyset position is based on the last returned ID:

108

Second request

Spring Data uses that position to retrieve:

ID	Employee
107	Robert
106	James
105	Michael

Conceptually, the generated SQL uses:

SELECT *
FROM EMPLOYEE
WHERE ID < 108
ORDER BY ID DESC
FETCH FIRST 4 ROWS ONLY;


The additional row helps determine whether more results exist.

Key advantage: No large OFFSET is required.

3. Required Maven Dependency

For Spring Boot 3.5.9:

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>


The scrolling interfaces are provided through Spring Data Commons.

Imports
import org.springframework.data.domain.Window;
import org.springframework.data.domain.ScrollPosition;
import org.springframework.data.domain.KeysetScrollPosition;
import org.springframework.data.domain.Limit;
import org.springframework.data.domain.Sort;

4. Repository Implementation

Let's use an Employee entity for clarity.

Entity
@Entity
@Table(name = "EMPLOYEE")
public class Employee {

    @Id
    @Column(name = "EMPLOYEE_ID")
    private Long id;

    @Column(name = "EMPLOYEE_NAME")
    private String name;

    @Column(name = "STATUS")
    private String status;

    // Getters and setters
}

Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    Window<Employee> findByStatus(
            String status,
            ScrollPosition position,
            Limit limit,
            Sort sort
    );
}


Notice that we are not using Pageable.

Instead, we use:

ScrollPosition to specify where to resume.
Limit to specify how many records to retrieve.
Sort to specify the ordering.

Spring Data derives the query from the repository method.

5. Service Implementation
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class EmployeeService {

    private final EmployeeRepository repository;

    public Window<Employee> getEmployees(
            String status,
            KeysetScrollPosition position,
            int size) {

        if (size < 1 || size > 100) {
            throw new IllegalArgumentException(
                    "Size must be between 1 and 100");
        }

        Sort sort = Sort.by(
                Sort.Order.desc("id")
        );

        return repository.findByStatus(
                status,
                position,
                Limit.of(size),
                sort
        );
    }
}


Here, Spring Data handles the keyset predicate generation.

You don't need to manually write:

WHERE EMPLOYEE_ID < :lastId


Spring Data generates the appropriate condition from the supplied position and sorting.

6. Starting the First Window

For the initial request, use:

KeysetScrollPosition position =
        ScrollPosition.keyset();


Then:

Window<Employee> window =
        employeeService.getEmployees(
                "ACTIVE",
                position,
                20
        );


This retrieves the first window of up to 20 active employees.

Inspect the result
List<Employee> employees = window.getContent();

boolean hasNext = window.hasNext();

int count = window.size();

Obtain the next position
if (!window.isEmpty() && window.hasNext()) {

    ScrollPosition nextPosition =
            window.positionAt(window.size() - 1);
}


This is an important feature.

Spring Data calculates the next scrolling position from the returned entity and its sorting keys.

You don't have to manually extract the ID.

7. Fetching the Next Window

The complete scrolling sequence looks like this:

KeysetScrollPosition position =
        ScrollPosition.keyset();

Window<Employee> firstWindow =
        repository.findByStatus(
                "ACTIVE",
                position,
                Limit.of(20),
                Sort.by(Sort.Direction.DESC, "id")
        );

if (firstWindow.hasNext() && !firstWindow.isEmpty()) {

    KeysetScrollPosition nextPosition =
            (KeysetScrollPosition)
                    firstWindow.positionAt(
                            firstWindow.size() - 1
                    );

    Window<Employee> secondWindow =
            repository.findByStatus(
                    "ACTIVE",
                    nextPosition,
                    Limit.of(20),
                    Sort.by(Sort.Direction.DESC, "id")
            );
}


Spring Data automatically builds the keyset query for the second request.

The sorting must remain consistent across requests.

8. What About Multiple Sorting Columns?

This is where KeysetScrollPosition becomes especially valuable.

Suppose your enterprise application sorts employees by:

createdDate DESC
id DESC
Sort sort = Sort.by(
        Sort.Order.desc("createdDate"),
        Sort.Order.desc("id")
);


Spring Data uses the values of both columns to determine the next window.

Conceptually, Oracle receives a query similar to:

SELECT *
FROM EMPLOYEE
WHERE STATUS = 'ACTIVE'
  AND (
      CREATED_DATE < :lastCreatedDate
      OR (
          CREATED_DATE = :lastCreatedDate
          AND EMPLOYEE_ID < :lastId
      )
  )
ORDER BY CREATED_DATE DESC, EMPLOYEE_ID DESC
FETCH FIRST 21 ROWS ONLY;


You don't have to manually maintain this predicate.

Important requirements

For reliable keyset scrolling:

Sort keys should be non-null.
The ordering must be deterministic.
The primary key should uniquely identify records.
Sort-key values must be available in the returned entity or projection.
Sorting and filtering must remain unchanged while continuing a scroll.

Spring Data JPA can include the primary key as a tie-breaker when necessary.

9. Handling Concurrent Inserts and Deletes

Consider an enterprise approval queue.

Initial records:

ID	Status
105	PENDING
104	PENDING
103	PENDING
102	PENDING
101	PENDING

The user loads:

105, 104, 103

Now another user inserts ID 106.

With offset pagination, this could shift record positions and introduce duplicates.

With keyset scrolling, the next query continues after ID 103:

WHERE ID < 103


Therefore, the newly inserted record does not shift the next window.

But keyset scrolling is not snapshot isolation

Consider these changes:

Concurrent operation	Behavior
Insert with a higher ID	Does not shift previously loaded records
Delete an already loaded record	Does not shift the next window
Delete a not-yet-loaded record	That record will not appear
Update a non-sort field	Record may appear with updated values
Update a sort field	Can cause duplicates or omissions
Change a filter field	Can change which records qualify

For your enterprise application, I recommend using immutable sorting keys whenever possible.

10. Window<T> vs Slice<T>

This is the key architectural comparison.

Feature	Slice<T>	Window<T>
Main purpose	Page-oriented pagination	Scrolling
Supports Pageable	Yes	Uses ScrollPosition
Keyset support	Requires custom implementation	Built in
Offset support	Yes	Yes
Total count query	No	No
Has next	Yes	Yes
Cursor management	Manual	Framework-supported
Multi-column keysets	Manual	Framework-supported
Infinite scrolling	Good	Excellent
Load More	Good	Excellent

For a new enterprise implementation, I would prefer Window<T> over manually combining keyset queries with SliceImpl<T>.

11. Enterprise REST API Design

One consideration remains: KeysetScrollPosition is a Java object.

Angular cannot directly send that Java object to Spring Boot.

You need a cursor representation that can travel between requests.

For example:

First request

GET /api/employees?status=ACTIVE&size=20

Response:

{
  "data": [
    {
      "id": 105,
      "name": "John"
    },
    {
      "id": 104,
      "name": "David"
    }
  ],
  "nextCursor": "opaque-cursor-token",
  "hasNext": true
}


The cursor shown is illustrative, not a generated token.

Second request

GET /api/employees?status=ACTIVE&size=20&cursor=opaque-cursor-token

Your backend must:

Decode and validate the cursor.
Reconstruct the KeysetScrollPosition.
Execute the repository method.
Extract the next position from the returned Window.
Encode the next position into a new cursor.

Spring Data does not automatically provide a complete REST cursor encoding and validation contract.

For production, use an opaque, versioned cursor with integrity protection. Bind it to the sorting and filtering configuration to prevent invalid reuse.

12. Important Enterprise Considerations

For your Spring Boot 3.5.9 + Oracle application:

Concern	Recommendation
Pagination API	Window<T>
Position tracking	KeysetScrollPosition
Maximum window size	100
Default window size	20 or 25
Sorting	Stable, indexed columns
Filtering	Repository queries or supported Specifications
Cursor transport	Opaque encoded token
Cursor validation	Validate sorting/filter context
Concurrent record editing	Optimistic locking
Security	Apply row-level authorization in the query
Database privileges	Ordinary SELECT access
Angular UI	Load More or infinite scrolling
A performance recommendation

If your most common query is:

WHERE STATUS = 'PENDING'
ORDER BY CREATED_DATE DESC, EMPLOYEE_ID DESC


Consider an Oracle index:

CREATE INDEX IDX_EMPLOYEE_SCROLL
ON EMPLOYEE (
    STATUS,
    CREATED_DATE DESC,
    EMPLOYEE_ID DESC
);


Have your DBA evaluate the execution plan and existing indexes before creating it.

Final Recommendation

For your enterprise application, I recommend this design:

Spring Boot 3.5.9

Window<T> for retrieving batches.
KeysetScrollPosition for navigating between batches.
Limit for controlling batch size.
Stable sorting with a unique tie-breaker.
A reusable cursor codec and response DTO.

Oracle

Indexed filtering and sorting columns.
No Flashback privileges required.
No expensive deep offsets.

Angular 21

Store the returned cursor.
Request the next window using that cursor.
Reset the cursor when filters or sorting change.
Show Load More only when hasNext is true.

My architectural preference: Use Window<T> + KeysetScrollPosition for enterprise scrolling APIs, and reserve Page<T> for tables requiring numbered pages and total record counts.


