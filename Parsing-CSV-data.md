# Parsing a CSV file

We will use an example of a ficticious school rota containing the childs name, year and formroom number.
**formroom.csv**
"NAME","YEAR","FORMROOM"
"Simon",3,"3Q1"
"Philip",2,"2Q2"
"John",1,"1Q2"
"Jane",1,"1Q2"
"Anne",1,"1Q2"
"Steven",3,"3Q3"
"Julie",3,"3Q1"
"Susan",2,"2Q2"

We first must define the PEG to parse this file as follows:
**formroom.csv**
START <- FILE

FILE  <- LINE ( EOL LINE )*
LINE  <- CELL ( COMMA CELL )*
CELL  <- (!COMMA !EOL . )* 

EOL   <- WSP* [\x13\x10]
EOF   <- WSP* !.
COMMA <- ","
