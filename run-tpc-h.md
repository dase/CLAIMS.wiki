1. Install the CLAIMS successfully
1. Learn the DDL and DML of CLAIMS

    **NOTE:** the expressions and functions we supported now are limited!
1. generate tpc-h data according to [manual](http://www.tpc.org/tpc_documents_current_versions/pdf/tpc-h_v2.17.1.pdf) in _tpc-h-data-dir_, set sf=1
1. create table and load data from _tpc-h-data-dir, an example is at appendix. 

    **NOTE: ** Check CLAIMS is in local mode of hdfs mode, and the data_dir of CLAIMS should be a new one
1. run CLAIMS, and input "show tables" at client to see tables are loaded successfully  
1. run SQL of tpc-h

    **NOTE:** due to lack of some functions and some changes, we just support 1,3,5,6,10,12,17 now.

**Appendix**
```
create table part(
p_partkey bigint unsigned,
p_name varchar(55),
p_mfgr varchar(25),
p_brand varchar(10),
p_type varchar(25),
p_size int,
p_container varchar(10),
p_retailprice  decimal(4),
p_comment varchar(23)
);
create projection on part(
p_partkey,
p_name,
p_mfgr,
p_brand,
p_type,
p_size,
p_container,
p_retailprice,
p_comment
) number =  1 partitioned on p_partkey;
load table part from "/home/imdb/rawData/tpch-raw-data/tpch_sf1/part.tbl" with '|','\n';

create table supplier(
s_suppkey bigint unsigned,
s_name varchar(25),
s_address varchar(40),
s_nationkey bigint unsigned,
s_phone varchar(15),
s_acctbal decimal(4),
s_comment varchar(101)
);
create projection on supplier(
s_suppkey,
s_name,
s_address,
s_nationkey,
s_phone,
s_acctbal,
s_comment
) number = 1 partitioned on s_suppkey;
load table supplier from "/home/imdb/rawData/tpch-raw-data/tpch_sf1/supplier.tbl" with '|','\n';

create table partsupp(
ps_partkey bigint unsigned,
ps_suppkey bigint unsigned,
ps_availqty int,
ps_supplycost decimal(2),
ps_comment varchar(199)
);



create projection on partsupp(
ps_partkey,
ps_suppkey,
ps_availqty,
ps_supplycost,
ps_comment
) number = 1 partitioned on ps_partkey;
load table partsupp from "/home/imdb/rawData/tpch-raw-data/tpch_sf1/partsupp.tbl" with '|','\n';

create table customer(
c_custkey bigint unsigned,
c_name varchar(25),
c_address varchar(40),
c_nationkey bigint unsigned,
c_phone varchar(15),
c_acctbal decimal(4),
c_mktsegment varchar(10),
c_comment varchar(117)
);
create projection on customer(
c_custkey,
c_name,
c_address,
c_nationkey,
c_phone,
c_acctbal,
c_mktsegment,
c_comment
) number = 1 partitioned on c_custkey;
load table customer from "/home/imdb/rawData/tpch-raw-data/tpch_sf1/customer.tbl" with '|','\n';


create table orders(
o_orderkey bigint unsigned,
o_custkey bigint unsigned,
o_orderstatus varchar(1),
o_totalprice decimal(4),
o_orderdate date,
o_orderpriority varchar(15),
o_clerk varchar(15),
o_shippriority int,
o_comment varchar(79)
);
create projection on orders(
o_orderkey,
o_custkey,
o_orderstatus,
o_totalprice,
o_orderdate,
o_orderpriority,
o_clerk,
o_shippriority,
o_comment
) number = 1 partitioned on o_orderkey;
load table orders from "/home/imdb/rawData/tpch-raw-data/tpch_sf1/orders.tbl" with '|','\n';


create table lineitem(
l_orderkey bigint unsigned,
l_partkey bigint unsigned,
l_suppkey bigint unsigned,
l_linenumber int, 
l_quantity decimal(4),
l_extendedprice decimal(4),
l_discount decimal(4),
l_tax decimal(4),
l_returnflag varchar(1),
l_linestatus varchar(1),
l_shipdate date,
l_commitdate date,
l_receiptdate date,
l_shipinstruct varchar(25),
l_shipmode varchar(10),
l_comment varchar(44)
);

create projection on lineitem(
l_orderkey,
l_partkey,
l_suppkey,
l_linenumber,
l_quantity,
l_extendedprice,
l_discount,
l_tax,
l_returnflag,
l_linestatus,
l_shipdate,
l_commitdate,
l_receiptdate,
l_shipinstruct,
l_shipmode,
l_comment
) number = 1 partitioned on l_orderkey;

load table lineitem from "/home/imdb/rawData/tpch-raw-data/tpch_sf1/lineitem.tbl" with '|','\n';


create table nation(
n_nationkey bigint unsigned,
n_name varchar(25),
n_regionkey bigint unsigned,
n_comment varchar(152)
);

create projection on nation(
n_nationkey,
n_name,
n_regionkey,
n_comment
) number = 1 partitioned on n_nationkey;

load table nation from "/home/imdb/rawData/tpch-raw-data/tpch_sf1/nation.tbl" with '|','\n';




create table region(
r_regionkey bigint unsigned,
r_name varchar(25),
r_comment varchar(152)
);

create projection on region(
r_regionkey,
r_name,
r_comment
) number = 1 partitioned on r_regionkey;
load table region from "/home/imdb/rawData/tpch-raw-data/tpch_sf1/region.tbl" with '|','\n';
```