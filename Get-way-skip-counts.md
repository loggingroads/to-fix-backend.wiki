Get skip counts
```sql
  SELECT  
  attributes->'key' AS key,
  b.value AS way_id,
  attributes->'action' AS action,
  count(*) as skip_count
  FROM toupdates_stats a
  JOIN toupdates b on a.attributes->'key' = b.key
  WHERE attributes->'action'='skip' 
  GROUP BY attributes->'key', b.value, attributes->'action'
  ORDER BY skip_count DESC;
```

Get total counts by action type
```sql
  SELECT action, count(*) from (
  SELECT
  attributes->'key' AS key,
  b.value AS way_id,
  attributes->'action' AS action,
  count(*) as skip_count
  FROM toupdates_stats a
  JOIN toupdates b on a.attributes->'key' = b.key
  GROUP BY attributes->'key', b.value, attributes->'action'
  ORDER BY skip_count DESC ) a GROUP BY action ;
```

