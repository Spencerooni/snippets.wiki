http://stackoverflow.com/questions/1430456/how-to-drop-sql-default-constraint-without-knowing-its-name/17303369#17303369

    DECLARE @ObjectName NVARCHAR(100)
    SELECT OBJECT_NAME([default_object_id]) FROM SYS.COLUMNS
    WHERE [object_id] = OBJECT_ID('[dbo].[UserAccount]') AND [name] = 'FailedLogonCount';
    EXEC('ALTER TABLE [dbo].[UserAccount] DROP CONSTRAINT ' + @ObjectName)