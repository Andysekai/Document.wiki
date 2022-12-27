* 外部キー取得 <br>
`with cte_columns as(`
        `select`
                `sys.tables.object_id,`
                `sys.columns.column_id,`
                `sys.tables.name as table_name,`
                `sys.columns.name as column_name`
        `from sys.tables`
                `inner join sys.columns`
                        `on sys.tables.object_id = sys.columns.object_id`
        `where`
                `sys.tables.type = 'U'`
`)`
`select`
    `sys.foreign_keys.name as [Constraint],`
    `(case`
      `when sys.foreign_keys.delete_referential_action_desc = 'NO_ACTION' then 'NO ACTION'`
      `when sys.foreign_keys.delete_referential_action_desc = 'SET_NULL' then 'SET NULL'`
      `else sys.foreign_keys.delete_referential_action_desc`
      `end`
     `) as 'delete_referential_action_desc',`
     `(case`
      `when sys.foreign_keys.update_referential_action_desc = 'NO_ACTION' then 'NO ACTION'`
      `when sys.foreign_keys.update_referential_action_desc = 'SET_NULL' then 'SET NULL'`
      `else sys.foreign_keys.update_referential_action_desc`
      `end`
     `) as 'update_referential_action_desc',`
    `sys.foreign_keys.delete_referential_action_desc,`
    `sys.foreign_keys.update_referential_action_desc,`
    `sys.foreign_keys.type,`
    `sys.foreign_keys.type_desc,`
        `cte_columns.table_name as [Table],`
        `cte_columns.column_name as [Column],`
    `sys.foreign_keys.delete_referential_action,`
    `sys.foreign_keys.update_referential_action,`
        `referenced_columns.table_name as [ReferencedTable],`
        `referenced_columns.column_name as [ReferencedColumn]`
`from sys.foreign_keys`
        `inner join sys.foreign_key_columns`
                `on sys.foreign_keys.object_id = sys.foreign_key_columns.constraint_object_id`
        `inner join cte_columns`
                `on sys.foreign_key_columns.parent_object_id = cte_columns.object_id and`
                        `sys.foreign_key_columns.parent_column_id = cte_columns.column_id`
        `inner join cte_columns as referenced_columns`
                `on sys.foreign_key_columns.referenced_object_id = referenced_columns.object_id and`
                        `sys.foreign_key_columns.referenced_column_id = referenced_columns.column_id`
`order by`
        `[Table], [Column], [Type];`

# インデックス取得 <br>
`SELECT
    indx.name as 'インデックス名'   -- インデックス名
    , tal.name  as 'テーブル名'  -- テーブル名
    , clmns.name as 'カラム名' -- インデックスのカラム名
    , indx.type_desc
    , indx.is_unique
    , (CASE
        WHEN indx.is_unique = 1 THEN 'UNIQUE'
        ELSE ''
      END)  as 'is_unique'
FROM sys.index_columns AS indx_clmns
JOIN sys.indexes AS indx 
    ON indx_clmns.object_id = indx.object_id AND indx.index_id = indx_clmns.index_id
JOIN sys.columns AS clmns
    ON indx.object_id = clmns.object_id AND indx_clmns.column_id = clmns.column_id
JOIN sys.objects as tal
    ON clmns.object_id = tal.object_id
where tal.name not like 'sys%' 
and tal.name not like 'plan_%' 
and tal.name not like 'td_%' 
and tal.name not like 'db_%' 
and tal.name not like 'queue_%' 
and tal.name not like 'filestream_%' 
and tal.name not like 'sqlagent%' 
and tal.name not like 'filetable%' 
and tal.name not like 'wpr_%'  
and tal.name not like 'database_%' 
and tal.name not like 'email_%'
and tal.name not like 'ledger_%'
and tal.name not like 'backup_%'
and indx.name not like 'nci_wi_%' --AzureSQLサーバーで自動的に作成されたインデックスです
order by tal.name`

# デフォルト値取得　<br>
`SELECT col.TABLE_NAME,col.COLUMN_NAME,col.COLUMN_DEFAULT,col.IS_NULLABLE,col.DATA_TYPE FROM INFORMATION_SCHEMA.COLUMNS as col 
WHERE col.COLUMN_DEFAULT is not null`

# トリガー取得　<br>
`SELECT 
    O.name AS 'tableName'
    , O.type_desc AS 'objectType'
    , TR.name AS 'triggerName'
    , TE.type_desc AS 'triggerType'
    , S.definition AS 'query'
FROM sys.triggers TR
INNER JOIN sys.objects O
    ON TR.parent_id = O.object_id
INNER JOIN sys.trigger_events TE
    ON TE.object_id = TR.object_id
INNER JOIN sys.all_sql_modules S 
    ON S.object_id = TR.object_id`

# シーケンス情報 <br>
`SELECT 
sq.name as 'シーケンス名',
sq.start_value as 'Start値',
sq.current_value as 'Current値',
sq.create_date as '作成日',
sq.modify_date as '変更日' 
FROM sys.sequences as sq`

# 統計情報の更新状況の確認 <br>
`SELECT
    so.name
    , ss.name
    , ss.auto_created
    , ss.user_created
    , ss.no_recompute
    , STATS_DATE(ss.object_id, ss.stats_id)
FROM
    sys.objects AS so
    LEFT JOIN
        sys.stats AS ss
    ON
        ss.object_id = so.object_id
WHERE
    type = ‘U’
ORDER BY
    so.name`



