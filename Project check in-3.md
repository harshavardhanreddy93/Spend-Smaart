# Project Check-in 3: High-Level Integration and Demonstration

Fall 2026 | Due Week 16 | SpendSmart (Android) **Name:** Kallu Harsha Vardhan Reddy **Student ID:** Q294V924

---

## 1. Application Integration

### From Schema to Working App

Check-in 2 ended with a five-table 3NF schema: `Category`, `Payment_Method`, `Expense`, `Tag` and `Expense_Tag`. In Check-in 3, I connected that schema to the SpendSmart app. I could not get Android Studio to work on my laptop, so I built the app in Python with BeeWare: Toga draws the screens and Briefcase packages the same code as an Android APK. Peewee is the ORM layer between the screens and SQLite.

### Architecture

Every request goes through the same layers, top to bottom:

| Layer | File | Responsibility |
| --- | --- | --- |
| Screens (UI) | `app.py` | Four screens: expense history, add/edit expense, categories, monthly budget |
| Front-end validation | `validation.py` | Checks every input before anything is sent to the database |
| Service (data access) | `service.py` | Add, edit, delete, list, filter and monthly totals, written with the ORM |
| ORM models | `models.py` | The five 3NF tables as Peewee classes with the same keys and constraints |
| Database setup | `database.py` | Opens SQLite, turns on foreign keys, creates tables, loads the Check-in 2 sample data, prints every SQL statement |
| Storage | `spendsmart.db` | SQLite file on the device |

### ORM Mapping: Tables to Classes

Each Check-in 2 table became one Peewee class. Table names, column names, keys and constraints match the Check-in 2 SQL.

| Check-in 2 table | Peewee class | Keys and constraints carried over |
| --- | --- | --- |
| Category | `Category` | PK category_id; name UNIQUE; CHECK (monthly_budget >= 0) |
| Payment_Method | `PaymentMethod` | PK method_id; method_name UNIQUE |
| Expense | `Expense` | PK expense_id; FK category_id, FK method_id; CHECK (amount > 0) |
| Tag | `Tag` | PK tag_id; tag_name UNIQUE |
| Expense_Tag | `ExpenseTag` | Composite PK (expense_id, tag_id); both FKs ON DELETE CASCADE |

Example from `models.py`:

```python
class Expense(BaseModel):
    expense_id = AutoField()
    category = ForeignKeyField(Category, column_name="category_id", backref="expenses")
    method = ForeignKeyField(PaymentMethod, column_name="method_id", backref="expenses")
    amount = FloatField(constraints=[Check("amount > 0")])
    expense_date = TextField()
    note = TextField(null=True)

    class Meta:
        table_name = "Expense"
```

One detail mattered: SQLite ignores foreign keys and `ON DELETE CASCADE` unless `PRAGMA foreign_keys = ON` is set. `database.py` opens the database with `pragmas={"foreign_keys": 1}`, so the constraints from Check-in 2 are actually enforced.

### How the ORM Brings the Core Features to Life

| App feature | ORM call (`service.py`) | SQL the ORM sends |
| --- | --- | --- |
| Expense history | `Expense.select()` joined with Category and PaymentMethod | `SELECT … FROM Expense INNER JOIN Category … INNER JOIN Payment_Method` |
| Add expense with tags | `Expense.create()`, `Tag.get_or_create()`, `ExpenseTag.create()` in one transaction | `INSERT INTO Expense, Tag, Expense_Tag` |
| Edit expense | `expense.save()` | `UPDATE Expense … WHERE expense_id = ?` |
| Delete expense | `Expense.delete().where(…)` | `DELETE FROM Expense`; the database cascades to Expense_Tag |
| Add category | `Category.create()` | `INSERT INTO Category` |
| Monthly budget | Category LEFT OUTER JOIN Expense with SUM(amount) per category | `SELECT … SUM … GROUP BY category_id` |

These features also show that the Check-in 2 anomalies stay fixed in the running app. Editing the Latte amount changes one Expense row. A category such as Books can be added before any expense exists. Deleting the only Transport expense keeps the Transport category and the Cash method.

---

## 2. Front-End Integrity and Validation

Invalid input is stopped twice. First, `validation.py` checks every field when the user presses Save. If anything is wrong, the app shows red messages and **no SQL is sent**; the log prints `VALIDATION BLOCKED SAVE` instead of an INSERT. Second, the database constraints from Check-in 2 (CHECK, UNIQUE, FOREIGN KEY) reject anything that gets past the app, and the app catches that error and shows it instead of crashing.

### Validation Rules

| Field | Rule | Message shown |
| --- | --- | --- |
| Amount | Required | Amount is required. |
| Amount | Must be a number (also blocks "nan" and "inf") | Amount must be a number, like 4.50. |
| Amount | Greater than 0, at most $10,000 | Amount must be greater than 0. |
| Amount | At most 2 decimal places | Amount can have at most 2 decimal places. |
| Category | Must be chosen | Please choose a category. |
| Payment method | Must be chosen | Please choose a payment method. |
| Date | Real date in YYYY-MM-DD format | Date must be a real date in YYYY-MM-DD format. |
| Date | Not in the future | Date cannot be in the future. |
| Note | 100 characters or less | Note must be 100 characters or less. |
| Tags | Letters, numbers, spaces and "-" only; 20 characters max; stored lowercase with duplicates removed | Tag 'x' can only use letters, numbers, spaces and '-'. |
| Category name | Required, 30 characters max, not a duplicate (any letter case) | A category called 'food' already exists. |
| Monthly budget | Required number, not negative | Budget cannot be negative. |

### Database as the Second Safety Net

| Constraint (Check-in 2 SQL) | What it blocks | Tested by |
| --- | --- | --- |
| CHECK (amount > 0) | Zero or negative amounts | `test_database_blocks_zero_amount` |
| FOREIGN KEY (category_id) | An expense pointing to a category that does not exist | `test_database_blocks_unknown_category` |
| UNIQUE (name) | Two categories with the same name | `test_database_blocks_duplicate_category` |
| ON DELETE CASCADE | Orphan Expense_Tag rows after a delete | `test_delete_cascades_to_expense_tag_only` |

The database tests insert bad rows directly through the ORM, skipping the app's validation, to prove the database rejects them on its own.

---

## 3. Testing and Demo Video

**Demo video:** PASTE_YOUR_VIDEO_LINK_HERE

The video follows the test cases below in order, starting from the Check-in 2 sample data (Latte, Bus top-up, Lunch).

### Demo Platform

Briefcase built SpendSmart as an Android APK (`BUILD SUCCESSFUL`, `app-debug.apk`, about 45 MB). The Android emulator would not display on my laptop because of a graphics and virtualization problem, and my only phone is an iPhone, which cannot install an APK. The video therefore shows the same app code running in Briefcase's desktop dev mode. The screens, validation, ORM and database are identical in both builds. Only the window around them differs.

### Required Test Cases

| ID | Test | Steps / input | Expected result | Result |
| --- | --- | --- | --- | --- |
| TC1 | App loads data through the ORM | Open the app | History shows Lunch, Bus top-up, Latte with category, payment method and tags | Pass |
| TC2 | Empty form is blocked | Add → Save with every field empty | Red messages for amount, category and payment method; no INSERT in the log | Pass |
| TC3 | Invalid amounts are blocked | Amount abc, then 0, then -5 | "must be a number", then "greater than 0" twice; nothing saved | Pass |
| TC4 | Invalid date is blocked | Date 12/01/2026 | "Date must be a real date in YYYY-MM-DD format" | Pass |
| TC5 | Invalid tag is blocked | Tags fun! | "can only use letters, numbers, spaces and '-'" | Pass |
| TC6 | Valid expense is saved | 6.00, Food, Cash, today, note, tags weekend, campus | New row at the top with tags "campus, weekend" | Pass |
| TC7 | Filter by category | Show: Transport | Only Bus top-up is listed | Pass |
| TC8 | Edit updates one row | Latte → Edit → amount 4.75 → Save | Latte shows $4.75; one UPDATE on Expense | Pass |
| TC9 | Delete cascades only link rows | Bus top-up → Delete → confirm | Bus top-up is gone; Transport is still in Categories | Pass |
| TC10 | Category without expenses | Categories → Books, budget 40 | Books is listed (Check-in 2 insertion anomaly fixed) | Pass |
| TC11 | Duplicate category is blocked | Categories → food, budget 50 | "A category called 'food' already exists"; nothing saved | Pass |
| TC12 | Monthly budget report | Budget → 2026-09 → Show | Spending per category compared with its budget | Pass |
| TC13 | Automated tests | `py -m briefcase dev --test` | 29 passed | Pass |

### Automated Tests

Three test files run with pytest through Briefcase. All **29 tests passed**, both before and after the roadblock fix in section 4.

| File | Tests | What they cover |
| --- | --- | --- |
| `test_validation.py` | 18 | Every validation rule in section 2, including an empty form showing all errors at once |
| `test_database.py` | 10 | Sample data load, history joins, category filter, add with new tag, edit, delete cascade, category with no expenses, and the three database constraints |
| `test_app.py` | 1 | Briefcase's starter test |

---

## 4. Overcoming an Abstraction Roadblock

### The Roadblock: N+1 Queries Hidden by the ORM

The history screen shows each expense with its category name, payment method and tags. The first version of `list_expenses` read them the natural ORM way: `e.category.name`, `e.method.method_name` and a loop over `e.expense_tags`. In Python these look like reading plain values, and the screen showed the right data, so nothing looked wrong.

### Bypassing the Abstraction: Reading the Real SQL

Peewee does not show the SQL it runs. I turned on its logger in `database.py` so every statement is printed with the prefix `SQL:`, then saved the output to a file and kept only the SQL lines:

```
py -m briefcase dev > run_before.txt 2>&1
findstr /b "SQL:" run_before.txt > ..\Checkin_3\sql_log_before_fix.txt
find /c "SELECT" ..\Checkin_3\sql_log_before_fix.txt
```

The log showed one query for the expense list, followed by a burst of small queries for every single expense. An excerpt from `sql_log_before_fix.txt`:

```
SQL: ('SELECT "t1"."category_id", "t1"."name", "t1"."monthly_budget" FROM "Category" AS "t1" WHERE ("t1"."category_id" = ?) LIMIT ? OFFSET ?', [2, 1, 0])
SQL: ('SELECT "t1"."method_id", "t1"."method_name" FROM "Payment_Method" AS "t1" WHERE ("t1"."method_id" = ?) LIMIT ? OFFSET ?', [2, 1, 0])
SQL: ('SELECT "t1"."expense_id", "t1"."tag_id" FROM "Expense_Tag" AS "t1" WHERE ("t1"."expense_id" = ?)', [1])
SQL: ('SELECT "t1"."tag_id", "t1"."tag_name" FROM "Tag" AS "t1" WHERE ("t1"."tag_id" = ?) LIMIT ? OFFSET ?', [1, 1, 0])
SQL: ('SELECT "t1"."tag_id", "t1"."tag_name" FROM "Tag" AS "t1" WHERE ("t1"."tag_id" = ?) LIMIT ? OFFSET ?', [2, 1, 0])
SQL: ('SELECT "t1"."category_id", "t1"."name", "t1"."monthly_budget" FROM "Category" AS "t1" WHERE ("t1"."category_id" = ?) LIMIT ? OFFSET ?', [1, 1, 0])
SQL: ('SELECT "t1"."method_id", "t1"."method_name" FROM "Payment_Method" AS "t1" WHERE ("t1"."method_id" = ?) LIMIT ? OFFSET ?', [1, 1, 0])
```

For each expense the ORM ran one query on Category, one on Payment_Method, one on Expense_Tag, and one more on Tag for every tag. It also fetched the same rows again and again: category 1 (Food) and method 1 (Card) were read once per expense. This is the **N+1 query problem**: 1 query for the list plus extra queries for each of the N rows.

### Measuring It

| | SELECT lines in log | Setup queries (row count, category dropdown) | Queries for the history screen |
| --- | --- | --- | --- |
| Before fix | 21 | 2 | **19** |
| After fix | 4 | 2 | **2** |

With 4 expenses the screen needed 19 queries. The count grows with every expense and every tag, so a semester of spending would mean hundreds of queries just to open the history screen.

### The Fix

In SQL I would write this as a JOIN, so I told the ORM to do the same. The new `list_expenses` loads expenses together with their category and payment method in one joined query, then loads all tags for those expenses in a second query:

```python
query = (
    Expense.select(Expense, Category, PaymentMethod)
    .join(Category)
    .switch(Expense)
    .join(PaymentMethod)
    .order_by(Expense.expense_date.desc(), Expense.expense_id.desc())
)

links = (
    ExpenseTag.select(ExpenseTag, Tag)
    .join(Tag)
    .where(ExpenseTag.expense.in_(ids))
)
```

The first query becomes `SELECT … FROM "Expense" INNER JOIN "Category" … INNER JOIN "Payment_Method" …`, and the second becomes `SELECT … FROM "Expense_Tag" INNER JOIN "Tag" … WHERE expense_id IN (…)`.

### Verifying the Fix

1. I ran the same capture again and saved `sql_log_after_fix.txt`. The SELECT count dropped from 21 to 4, so the history screen went from 19 queries to 2.
2. I re-ran all automated tests. All 29 still passed, including the test that checks each expense shows the right category, payment method and tags, so the screen data did not change.
3. The history screen in the app looked exactly the same before and after.

Both log files are in the `Checkin_3` folder.

---

## 5. Entity-Relationship Diagram

The ER diagram was moved from Check-in 2 to Check-in 3. It shows the final 3NF schema that the app uses.

![SpendSmart ER diagram: 5 tables, 4 one-to-many links](er_diagram.png)

- Category 1 : N Expense (each expense has exactly one category)
- Payment_Method 1 : N Expense (each expense is paid with exactly one method)
- Expense M : N Tag, implemented as Expense 1 : N Expense_Tag and Tag 1 : N Expense_Tag

---

## 6. AI Use and Reflection

### AI Use in This Check-in

My Check-in 1 plan said I would use AI as a tutor and not to generate my whole app. For Check-in 3, I fell short of that plan. With the deadline close and Android Studio not working on my laptop, Claude wrote the app code (`models.py`, `database.py`, `validation.py`, `service.py`, `app.py` and the tests) from my Check-in 2 schema. My own work was:

- Setting up the toolchain: Python, Briefcase, the Android SDK and the emulator settings, including fixing errors along the way (a full C: drive, a broken virtual environment, Windows blocking pip, the project folder path).
- Running every test and every screen myself and checking that the results matched my Check-in 2 data.
- Capturing the SQL logs, counting the queries (19 before, 2 after), applying the JOIN fix and re-running the tests to confirm it.
- Recording the demo video.

I can explain how each layer works and why the JOIN fix removes the extra queries. In the next project, I will write the first version of the data layer myself and use AI only to review it, as my original plan said.

### Reflection on My Troubleshooting Process

Most of my time in this check-in went into the environment, not the code. Android Studio would not run, my C: drive had only 1.6 GB free, and pip failed until I moved the Android tools to my D: drive. The emulator then needed hardware virtualization turned on in Windows, and even after that its window would not show on my screen. I learned to read error messages for the one line that matters, such as "No space left on device" or "x86_64 emulation currently requires hardware acceleration", instead of retrying the same command.

The database lesson was the N+1 roadblock. The history screen showed correct data, so I assumed the ORM was doing the right thing. Only when I printed the real SQL did I see 19 queries for 4 expenses, with the same Food and Card rows fetched again and again. My relational algebra and 3NF work made the fix obvious: the screen needs Expense joined with Category and Payment_Method, which is one query. Correct output is not the same as efficient SQL, and the only way to know what an ORM does is to look at the queries it sends.
