# SQL 基础

本笔记以关系数据库的通用 SQL 语义为主。具体语法和函数可能因 MySQL、PostgreSQL、SQLite 等数据库而不同。

## 一、基本术语

| 术语 | 含义 |
| --- | --- |
| 数据库（database） | 保存有组织数据的容器 |
| 数据表（table） | 同类型数据的结构化集合 |
| 模式（schema） | 表结构、约束、索引和命名空间的集合 |
| 列（column） | 表中具有名称和类型的字段 |
| 行（row） | 表中的一条记录 |
| 主键（primary key） | 唯一标识一行的一列或一组列 |
| 外键（foreign key） | 引用另一张表主键或唯一键的约束 |

## 二、查询语法结构

最基本的查询顺序：

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
WHERE active = TRUE
GROUP BY department
HAVING COUNT(*) > 5
ORDER BY employee_count DESC;
```

SQL 的逻辑处理顺序通常可理解为：

```text
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

这也是为什么 `WHERE` 不能直接使用聚合函数，而 `HAVING` 可以过滤分组结果。

## 三、增删改

```sql
INSERT INTO employees (name, department, active)
VALUES ('Alice', 'Engineering', TRUE);

UPDATE employees
SET active = FALSE
WHERE id = 42;

DELETE FROM employees
WHERE id = 42;
```

执行 `UPDATE` 或 `DELETE` 前先用相同的 `WHERE` 条件运行 `SELECT`，并在事务中确认影响行数。

## 四、约束与索引

| 约束 | 作用 |
| --- | --- |
| `PRIMARY KEY` | 唯一且非空，标识记录 |
| `UNIQUE` | 保证列值唯一 |
| `FOREIGN KEY` | 维护表间引用关系 |
| `NOT NULL` | 禁止空值 |
| `CHECK` | 限制合法取值范围 |

索引可以加速过滤、连接和排序，但会增加写入成本与存储占用。应按真实查询建立索引，避免盲目给每一列加索引。

## 五、事务

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

事务通常遵循 ACID：原子性、一致性、隔离性和持久性。并发事务仍可能出现脏读、不可重复读、幻读或写冲突，实际行为取决于隔离级别。
