This is a list of all SQL Queries used in FlippetyFloppety.  
The list is in this format: **purpose** _typeOfQuery_ `query`  

***

# Login
* **Test valid Researcher credentials** _[Selection Query]_ `SELECT COUNT(*) AS validUser FROM researcher WHERE rsid=? AND rpwd=?`  
 * Note that ? are values entered by the user and inputted to avoid SQL Injection attacks.  
* **Test valid Supervisor credentials** _[Selection Query]_ `SELECT COUNT(*) AS validUser FROM supervisor WHERE ssid=? AND spwd=?`  
 * Note that ? are values entered by the user and inputted to avoid SQL Injection attacks.
# Inventory

# Experiment
*  **Selection on name** _[Selection Query]_ `select * from experiment NATURAL JOIN labbook where booknum like '%" + eItem + "%' or ename like '%" + eItem + "%'`
*  **Selection on not name** _[Selection Query]_ `SELECT * FROM experiment NATURAL JOIN labbook where booknum not like '%' + ename or ename NOT LIKE '%" + eItem + "%'`  
* **Insert a new experiment** _[Insert Query]_ `INSERT INTO experiment (booknum, cdate, pagenum, ename) VALUES (?,?,?,?)`  
* **Insert lab created item into inventory** _[Insert Query]_ `"INSERT INTO inventory VALUES (inc_iid.nextval,?,?,?,?)`  
* **Insert into lab created** _[Insert Query]_ `INSERT INTO labcreated (iid, amnt, units, booknum, datelc) VALUES (?,?,?,?,?)`  
* **Get current iid based on sequence** _[Select Sequence]_ `SELECT inc_iid.currval from inventory`  
* **Get researcher w/ booknum**_[Selection Query]_ `SELECT rsid FROM researcher NATURAL JOIN labbook WHERE booknum=?`  
* **Update rcreatesi** _[Insert Query]_ `INSERT INTO rcreatesi (rsid, iid) VALUES (?,?)`    
* **Update rupdatei** _[Insert Query]_ `INSERT INTO rupdatei (rsid, iid, lastchecked) values (?, ?, ?)`  
* **Get Current Inventory Qty** _[Selection Query]_ `SELECT qnty FROM inventory WHERE iid=?`  
* **Update Inventory based on items used in Experiment** _[Update Query]_ `UPDATE inventory SET " + columnName + "=" + newVal + ", datec=? where iid=" + iid`  
* **Link Inv Item Used with Experiment** _[Insert Query]_ `INSERT INTO eusesi (booknum, cdate, iid, qtyUsed) VALUES (?,?,?,?)`  
* **Display all inv items used in Experiment** _[Selection Query]_ `select booknum, qtyUsed, iid, ename, iname, iloc, qnty as qntyRemaining from eusesi natural join experiment natural join inventory where booknum=? and cdate=?`

# Log  
#### URGENT!  
* **Select inventory items that are low in quantity or 0** _[Selection Query]_ `SELECT * FROM consumable NATURAL JOIN inventory WHERE amnt < 50 `  

#### Inspection Log  
* **Display all inspections** _[Selection Query w/ Join]_ `SELECT * FROM inspection NATURAL JOIN machinery NATURAL JOIN equipment NATURAL JOIN inventory NATURAL JOIN rinspectm NATURAL JOIN SUPERVISOR ORDER BY iid ASC`  
 * Note that the order by is selected by the user, is one of "iid, *, sname, dateInspected" and can be done in either ASC or DESC order.  
 * Likewise, the selection can be projected to display only a subset of the columns available in the table as a result of the natural joins. 
  
#### Breakdown Log  
* **Display all breakdowns** _[Selection Query w/ Join]_ `SELECT * FROM breakdown NATURAL JOIN machinery NATURAL JOIN equipment NATURAL JOIN inventory ORDER BY iname ASC`  
 * Note that the order by is selected by the user, is one of "iname, *, breakdownDate" and can be done in either ASC or DESC order.  
 * Likewise, the selection can be projected to display only a subset of the columns available in the table as a result of the natural joins. 

#### Statistics  
* **Number of researchers** _[Selection Query w/ Count]_ `SELECT COUNT(*) AS numResearchers FROM researcher`  
* **Number of supervisors** _[Selection Query w/ Count]_ `SELECT COUNT(*) AS numSuper FROM supervisor`  
* **Number of experiments** _[Selection Query w/ Count]_ `SELECT COUNT(*) AS numExp FROM experiment`  
* **Supervisor w/ max inspections** _[Selection Query w/ Nested Aggregation]_ `select max(numInspections) as maxNum from (select count(*) as numInspections, ssid from rinspectm group by ssid)`  
* **Name of Supervisor w/ max inspections** _[Selection Query w/ Join]_ `select sname from (select count(*) as maxNum, sname from rinspectm natural join supervisor group by sname) where maxNum = ?`  
 * Note that '?' corresponds to the result obtained from the prior query
* **Supervisor w/ min inspections** _[Selection Query w/ Nested Aggregation]_ `select min(numInspections) as minNum from (select count(*) as numInspections, ssid from rinspectm group by ssid)`  
* **Name of Supervisor w/ min inspections** _[Selection Query w/ Join]_ `select sname from (select count(*) as minNum, sname from rinspectm natural join supervisor group by sname) where minNum = ?`  
 * Note that '?' corresponds to the result obtained from the prior query
* **Name of Supervisor who inspected ALL machines** _[Selection Query w/ Division]_ `select sname from supervisor s where not exists (select * from machinery m where not exists(select * from rinspectm i where i.ssid=s.ssid and i.iid=m.iid))`  
* **Create view to query supplier count** _[Create View]_ `create or replace view groupedCount as select count(*) as supplierCount, supplier from productinfo group by supplier` 
 * Create or replace view is used as we do not want to encounter an error where it tries to create a view of name groupedCount when it already exists.  
* **Selecting Supplier we order the most from** _[Selection from View]_ `select supplier from groupedCount where supplierCount = (select max(supplierCount) from groupedCount)`  
* **Calculating Average Breakdowns/Year** _[Selection w/ Multiple Aggregates]_ `select min(breakdownDate) as oldest, max(breakdownDate) as recent, count(*) as numBreakdowns from breakdown order by breakdownDate ASC`

# User Settings
*  **Creating a new researcher** _[Insertion Query]_ `INSERT INTO researcher VALUES (rsid, rname, rpwd);`

# Inventory
*  **Selection on name** _[Selection Query]_ `SELECT * FROM inventory WHERE iname LIKE '%invItem%'`
*  **Selection on not name** _[Selection Query]_ `SELECT * FROM inventory WHERE iname NOT LIKE '%invItem%'`
* **Get more info on Inventory** _[Selection with natural/left join]_ `select rsid, iid, iname, lastchecked, supplier, ordernum from rupdatei natural join inventory natural left join equipment where iid=?`
*  **Selection on = amount** _[Selection Query]_ `SELECT * FROM inventory WHERE qty = invAmount`
*  **Selection on < amount** _[Selection Query]_ `SELECT * FROM inventory WHERE qty < invAmount`
*  **Selection on > amount** _[Selection Query]_ `SELECT * FROM inventory WHERE qty > invAmount`
*  **Selection on AND names** _[Selection Query]_ `SELECT * FROM inventory WHERE iname LIKE '%firstAssociate%' AND iname LIKE '%secondAssociate%'`
*  **Selection on OR names** _[Selection Query]_ `SELECT * FROM inventory WHERE iname LIKE '%firstAssociate%' OR iname LIKE '%secondAssociate%'`