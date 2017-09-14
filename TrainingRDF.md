
# Obtain test data
* Original data  
Methylation variation dataset for monocytes ... download from [here](http://imethyl.iwate-megabank.org/downloads/Mono.WGBS.stats.txt.gz)  
Methylation variation dataset for CD4+ T cells ... download from [here](http://imethyl.iwate-megabank.org/downloads/CD4T.WGBS.stats.txt.gz)  
* Small data

# Install virtuoso on macOS (Sierra 10.12.6)
See http://wiki.lifesciencedb.jp/mw/BH12.12/SPARQLthon8/TogoGenome-Virtuoso7

# Virtuoso起動 & データインポート
### Virtuoso起動
```
$ cd (/path/to/install/directory/)var/lib/virtuoso/db
$ (/path/to/install/directory/)bin/virtuoso-t -f &
```
### isql(コマンドラインツール)起動
```
$ (/path/to/install/directory/)bin/isql 1111 dba dba
```
### データインポート
```
SQL > log_enable(2,1);  
SQL > DB.DBA.TTLP_MT (file_to_string_output('Mono.WGBS.stats.ttl'), '', 'http://iwate-megabank.org/imethyl');  
SQL > checkpoint;  
```
# SPARQL入力画面の表示
http://localhost:8890/sparql

### Query 1
```
SELECT (COUNT(*) AS ?count)  
FROM <http://iwate-megabank.org/imethyl>  
WHERE  
{  
  ?s ?p ?o  
}  
```

### Query 2
```
prefix imt: <http://iwate-megabank.org/imethyl/>  
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>  
  
SELECT ?s  
FROM <http://iwate-megabank.org/imethyl>  
WHERE  
{  
  ?s rdf:type imt:CpGMethylation  
} LIMIT 100  
```

### Query 3
```
prefix imt: <http://iwate-megabank.org/imethyl/>
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT ?met ?riVal ?medVal
FROM <http://iwate-megabank.org/imethyl>
WHERE
{
  ?met rdf:type imt:CpGMethylation . 
  ?met imt:hasRI ?riVal .
  ?met imt:hasMedian ?medVal
} LIMIT 100
```

### Query 4
```
prefix imt: <http://iwate-megabank.org/imethyl/>
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT ?met ?riVal ?medVal
FROM <http://iwate-megabank.org/imethyl>
WHERE
{
  ?met rdf:type imt:CpGMethylation . 
  ?met imt:hasRI ?riVal .
  ?met imt:hasMedian ?medVal .
  FILTER (?riVal >= 30)
} LIMIT 100
```

### Query 5
```
prefix imt: <http://iwate-megabank.org/imethyl/>
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT (AVG(?medVal) as ?medMean)
FROM <http://iwate-megabank.org/imethyl>
WHERE
{
  ?met rdf:type imt:CpGMethylation . 
  ?met imt:hasRI ?riVal .
  ?met imt:hasMedian ?medVal .
  FILTER (?riVal >= 30)
} 
```

### Query 6
```
prefix imt: <http://iwate-megabank.org/imethyl/>
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix faldo:  <http://biohackathon.org/resource/faldo#>
prefix ensmbl:   <http://identifiers.org/ensembl/>

SELECT ?chr ?pos ?riVal ?medVal
FROM <http://iwate-megabank.org/imethyl>
WHERE
{
  ?met rdf:type imt:CpGMethylation . 
  ?met imt:hasRI ?riVal .
  ?met imt:hasMedian ?medVal .
  ?met faldo:location [
    a faldo:Region;
    faldo:begin [
      a faldo:Position,
        faldo:ExactPosition;
      faldo:position ?pos;
      faldo:reference ?chr
    ]
  ]
  FILTER (?riVal >= 30)
  FILTER (?chr = ensmbl:hg19.1 && ?pos >= 100000 && ?pos <= 200000)
} LIMIT 100
```

### Query 7 (主語の省略)
```
prefix imt: <http://iwate-megabank.org/imethyl/>
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix faldo:  <http://biohackathon.org/resource/faldo#>
prefix ensmbl:   <http://identifiers.org/ensembl/>

SELECT ?chr ?pos ?riVal ?medVal
FROM <http://iwate-megabank.org/imethyl>
WHERE
{
  ?met rdf:type imt:CpGMethylation ; 
    imt:hasRI ?riVal ;
    imt:hasMedian ?medVal ;
    faldo:location [
      a faldo:Region;
      faldo:begin [
        a faldo:Position,
          faldo:ExactPosition;
        faldo:position ?pos;
        faldo:reference ?chr
      ]
    ]
  FILTER (?riVal >= 30)
  FILTER (?chr = ensmbl:hg19.1 && ?pos >= 100000 && ?pos <= 200000)
} LIMIT 100
```

# Read and try SPARQL in UniProt
http://sparql.uniprot.org
