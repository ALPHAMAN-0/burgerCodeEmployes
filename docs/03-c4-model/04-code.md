# C4 Level 4: Code, domain model of the Data Models component

This diagram shows the core domain model: the three tables and the role enum in `burgerCodeEmployes/models.py`. It is for developers. Only fields that the code declares are listed.

```mermaid
classDiagram
    class Role {
        <<enumeration>>
        cashier
        grill
        fry
        manager
    }
    class Employee {
        +int id
        +string name
        +Role role
        +float hourly_rate
        +bool active
    }
    class Shift {
        +int id
        +int employee_id
        +datetime clock_in
        +datetime clock_out
        +float hours
    }
    class TipAllocation {
        +int id
        +string date
        +float total_pool
        +string notes
    }
    Employee "1" --> "*" Shift : has shifts
    Employee --> Role : has role
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Role | Enum | Python `str` and `Enum` | One of `cashier`, `grill`, `fry`, `manager` |
| Employee | Table | SQLModel | A staff member with role, hourly rate (zero or more) and an active flag |
| Shift | Table | SQLModel | One work period. `hours` is set at clock-out. Open shifts have no `clock_out` and no `hours`. |
| TipAllocation | Table | SQLModel | Summary of one tip split: date (ISO text), total pool and notes. Per-employee lines are not stored. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Employee | Shift | One employee has many shifts through `Shift.employee_id` | Foreign key `employee.id` |
| Employee | Role | Each employee has one role | Enum column |

`TipAllocation` has no foreign key to the other tables in the code.

**Evidence:** `burgerCodeEmployes/models.py`
