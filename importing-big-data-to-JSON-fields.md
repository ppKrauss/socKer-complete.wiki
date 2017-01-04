see http://stackoverflow.com/a/41473308/287948

```sql
CREATE FOREIGN TABLE socker.tmp1 (
  namespace text,val int,label text,def_url text, info text
) SERVER files OPTIONS ( 
  filename '/home/peter/gits/socKer-complete/data/enum.csv', 
	format 'csv', 
	header 'true'
);
```