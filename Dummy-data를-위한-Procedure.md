```mysql
DELIMITER $$
CREATE PROCEDURE insertUsersDummyData()
BEGIN
    DECLARE i INT DEFAULT 1;
    while i <= 50 do
        if i <= 25 then
            insert into users(username, password, is_today_budget_notice, is_today_expense_notice, created_at, updated_at)
                value (concat('user', i), '$argon2id$v=19$m=16384,t=2,p=1$r4Y+8E4QJAnNiwzUUrg2kQ$07ttBI0+zxjHFIMrjdiTBclVts+KrnBL7Uv4IQm+EBk', 1, 1, '2023-01-01', '2023-01-01');
        else
            insert into users(username, password, is_today_budget_notice, is_today_expense_notice, created_at, updated_at)
                value (concat('user', i), '$argon2id$v=19$m=16384,t=2,p=1$r4Y+8E4QJAnNiwzUUrg2kQ$07ttBI0+zxjHFIMrjdiTBclVts+KrnBL7Uv4IQm+EBk', 0, 0, '2023-01-01', '2023-01-01');
        end if;
            insert into categories(user_id, category_name, created_at, updated_at)
                value (i, '식비','2023-01-01', '2023-01-01');
            insert into categories(user_id, category_name, created_at, updated_at)
                value (i, '교통비','2023-01-01', '2023-01-01');
            insert into categories(user_id, category_name, created_at, updated_at)
                value (i, '공과금','2023-01-01', '2023-01-01');
            insert into categories(user_id, category_name, created_at, updated_at)
                value (i, '생활용품','2023-01-01', '2023-01-01');
            insert into categories(user_id, category_name, created_at, updated_at)
                value (i, '통신비','2023-01-01', '2023-01-01');
            insert into categories(user_id, category_name, created_at, updated_at)
                value (i, '기타','2023-01-01', '2023-01-01');
            set i = i + 1;
        end while;
END $$
DELIMITER $$
call insertUsersDummyData();
drop procedure insertUsersDummyData;


DELIMITER $$
CREATE PROCEDURE insertBudgetsDummyData()
BEGIN
    DECLARE i INT DEFAULT 1;
    DECLARE j INT DEFAULT 10;
    while j <= 11 do
        while i <= 300 do
            if i%6 = 1 then
                insert into budgets(category_id, amount, budget_year_month, created_at)
                    value (i, 400000, concat('2023-', j, '-01'), concat('2023-', j, '-01'));

            elseif (i%6 = 2) then
                insert into budgets(category_id, amount, budget_year_month, created_at)
                    value (i, 100000, concat('2023-', j, '-01'), concat('2023-', j, '-01'));

            elseif (i%6 = 3) then
                insert into budgets(category_id, amount, budget_year_month, created_at)
                    value (i, 200000, concat('2023-', j, '-01'), concat('2023-', j, '-01'));

            elseif (i%6 = 4) then
                insert into budgets(category_id, amount, budget_year_month, created_at)
                    value (i, 300000, concat('2023-', j, '-01'), concat('2023-', j, '-01'));

            elseif (i%6 = 5) then
                insert into budgets(category_id, amount, budget_year_month, created_at)
                    value (i, 100000, concat('2023-', j, '-01'), concat('2023-', j, '-01'));

            else
                insert into budgets(category_id, amount, budget_year_month, created_at)
                    value (i, 300000, concat('2023-', j, '-01'), concat('2023-', j, '-01'));

            end if;
            set i = i + 1;
        end while;
        set i = 1;
        set j = j + 1;
    end while;
END $$
DELIMITER $$
call insertBudgetsDummyData();
drop procedure insertBudgetsDummyData;


DELIMITER $$
CREATE PROCEDURE insertExpensesDummyData()
BEGIN
    DECLARE i INT DEFAULT 10;
    DECLARE j INT DEFAULT 1;
    DECLARE x INT DEFAULT 1;

    while i <= 11 do
        while x <= 300 do
            if x % 6 = 1 then
                while j <= 30 do
                    insert into expenses(category_id, category_name, expense_method, amount, content, is_total_expense_apply, expense_at)
                        value (x, '식비', 'C', j*800 + 3000, '식비', i-10, concat('2023-', i, '-', j));
                set j = j + 1;
                end while;
            elseif (i % 6 = 2) then
                while j <= 30 do
                    insert into expenses(category_id, category_name, expense_method, amount, content, is_total_expense_apply, expense_at)
                        value (x, '교통비', 'C', 1200, '식비', i-10, concat('2023-', i, '-', j));
                set j = j + 1;
                end while;
            elseif (i % 6 = 3 and j = 14) then
                while j <= 30 do
                    insert into expenses(category_id, category_name, expense_method, amount, content, is_total_expense_apply, expense_at)
                        value (x, '공과금', 'C', 150000, '식비', i-10, concat('2023-', i, '-', j));
                    set j = j + 1;
                end while;
            elseif (i % 6 = 4) then
                while j <= 30 do
                    insert into expenses(category_id, category_name, expense_method, amount, content, is_total_expense_apply, expense_at)
                        value (x, '생활용품', 'C', j*1000 + 3000, '식비', i-10, concat('2023-', i, '-', j));
                    set j = j + 1;
                end while;
            elseif (i % 6 = 5 and j = 14) then
                while j <= 30 do
                    insert into expenses(category_id, category_name, expense_method, amount, content, is_total_expense_apply, expense_at)
                        value (x, '통신비', 'C', 80000, '식비', i-10, concat('2023-', i, '-', j));
                    set j = j + 1;
                end while;
            else
                while j <= 30 do
                    insert into expenses(category_id, category_name, expense_method, amount, content, is_total_expense_apply, expense_at)
                        value (x, '기타', 'C', j*2000 + 3000, '식비', i-10, concat('2023-', i, '-', j));
                    set j = j + 1;
                end while;
            end if;
            set j = 1;
            set x = x + 1;
        end while;
        set x = 1;
        set i = i + 1;
    end while;
END $$
DELIMITER $$
call insertExpensesDummyData();
drop procedure insertExpensesDummyData;
```