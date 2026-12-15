# Topic 9: Information Security and Privacy

Primary Slide Deck: `docs/Lectures/Lecture_Topic_9-Information_Security_and_Privacy-CS4513.pdf` (64 slides; reconciled Dec 6, 2026).
Textbook References: Silberschatz et al. Ch. 9 (and Ch. 4.7), Elmasri & Navathe 6th ed. Ch. 24 ("Database Security"), and Sara Baase Ch. 2 ("Information Privacy").

## 1. Introduction to Database Security Issues (Slides 3--16, Elmasri Ch. 24)
- Four types of security issues (Slide 4):
  - Legal and ethical issues.
  - Policy issues.
  - System-related issues.
  - The need to identify multiple security levels.
- Three threats to databases (Slide 5):
  - Loss of integrity.
  - Loss of availability.
  - Loss of confidentiality.
- Four control measures / countermeasures against these threats (Slides 5, 7--10):
  - 1. Access control: restricts access to the database as a whole via user accounts and passwords controlling the DBMS login process.
  - 2. Inference control: protects statistical databases (which answer summary/aggregate queries) so users cannot infer confidential individual values from statistical summaries.
  - 3. Flow control: prevents information from flowing explicitly or implicitly into unauthorized/less-protected objects; defends against covert channels.
  - 4. Data encryption: encodes sensitive data (such as credit card numbers transmitted over networks) using an encoding algorithm; only authorized users with decoding algorithms/keys can decipher it.
- Two types of database security mechanisms (Slide 6):
  - Discretionary security mechanisms: used to grant privileges to users.
  - Mandatory security mechanisms: used to enforce multilevel security.
- Database Administrator (DBA) and DBA/super-user account (Slides 11--12):
  - Central authority responsible for overall DBMS security, granting privileges, and classifying users and data per organizational policy.
  - Four powerful DBA capabilities and which control each enforces (high-yield mapping):
    - 1. Account creation -> controls access to the DBMS as a whole.
    - 2. Privilege granting -> controls discretionary authorization.
    - 3. Privilege revocation -> controls discretionary authorization.
    - 4. Security level assignment -> controls mandatory authorization.
- User accounts, system log, and database audits (Slides 13--16):
  - Users apply for an account, DBA issues account id and password, user logs in for every access.
  - System log (used for crash/transaction recovery) can be modified to record the user who applied every operation/update during each login session.
  - Database audit: reviewing the log over a time period when tampering is suspected.
  - Audit trail: a database log used mainly for security purposes.
  - Three after-the-fact purposes of audit trails (Slide 16):
    - Detect security breaches.
    - Repair damage caused by a security breach.
    - Trace who carried out the breach.

## 2. Discretionary Access Control (DAC): Granting, Revoking, Views, and RBAC (Slides 17--37)
- Two levels of discretionary privileges (Slides 18--20):
  - Account level (independent of specific relations): `CREATE SCHEMA` / `CREATE TABLE` (`CREATETAB`), `CREATE VIEW`, `ALTER` (add/remove attributes), `DROP` (delete relations/views), `MODIFY` (insert/delete/update tuples), `SELECT`.
  - Relation level (table level, covering both base relations and virtual/view relations).
- Access Matrix Model $M$ (Slide 20):
  - Rows represent subjects (users, accounts, programs).
  - Columns represent objects (relations, records, columns, views, operations).
  - Entry $M(i, j)$ specifies the privileges (read, write, update) that subject $i$ holds on object $j$.
- Owner account and SQL relation privileges (Slides 21--23):
  - Each relation $R$ has an owner account (typically the account that created it) holding all privileges on $R$ and able to grant privileges to others.
  - `SELECT` (retrieval/read privilege on $R$): NOT attribute-specific (use views for column restriction).
  - `MODIFY` privileges on $R$: split into `UPDATE`, `DELETE`, `INSERT`. Both `INSERT` and `UPDATE` can be restricted to specific attributes; `DELETE` is NOT attribute-specific.
  - `REFERENCES` privilege on $R$: allows referencing $R$ when specifying integrity constraints (e.g., foreign keys); can be restricted to specific attributes of $R$.
  - View creation requirement (Slide 23): to create a view, the account MUST have `SELECT` privilege on all relations involved in the view definition.
- Views as a discretionary authorization mechanism (Slides 24--27):
  - A view is a virtual relation defined by `CREATE VIEW v AS <query expression>;` that saves the query expression (substituted into queries using the view) rather than materializing a new base relation.
  - Hides restricted columns (e.g., `faculty` exposing `ID, name, dept_name` without `salary`) or restricted rows (e.g., `WHERE DNO = 5`) from unauthorized users, who are then granted `SELECT` on the view instead of the base table.
- Revoking privileges & `WITH GRANT OPTION` propagation (Slides 28--36):
  - `WITH GRANT OPTION` allows recipient $B$ to propagate the privilege to $C$.
  - When owner $A$ revokes the privilege from $B$ (`REVOKE ... FROM B`), all privileges $B$ propagated to $C$ based on that grant are automatically revoked by the DBMS (cascading revocation unless an independent grant path exists).
  - Slide 30--36 worked example (`EMPLOYEE(Name, Ssn, Bdate, Address, Sex, Salary, Dno)`, `DEPARTMENT(Dnumber, Dname, Mgr_ssn)`):
    - DBA grants table creation to A1: `GRANT CREATETAB TO A1;`
    - A1 creates `EMPLOYEE` and `DEPARTMENT` (becomes owner of both).
    - A1 grants non-propagatable insert/delete to A2: `GRANT INSERT, DELETE ON EMPLOYEE, DEPARTMENT TO A2;`
    - A1 grants propagatable select to A3: `GRANT SELECT ON EMPLOYEE, DEPARTMENT TO A3 WITH GRANT OPTION;`
    - A3 grants non-propagatable select on `EMPLOYEE` to A4: `GRANT SELECT ON EMPLOYEE TO A4;`
    - A1 revokes select on `EMPLOYEE` from A3 (`REVOKE SELECT ON EMPLOYEE FROM A3;`) -> DBMS automatically revokes A4's select on `EMPLOYEE` too.
    - A1 gives A3 restricted propagatable access via a view (`CREATE VIEW A3EMPLOYEE AS SELECT NAME, BDATE, ADDRESS FROM EMPLOYEE WHERE DNO = 5; GRANT SELECT ON A3EMPLOYEE TO A3 WITH GRANT OPTION;`).
    - A1 grants column-specific update to A4: `GRANT UPDATE ON EMPLOYEE (SALARY) TO A4;` (note: `UPDATE` and `INSERT` can specify attributes; `SELECT` and `DELETE` cannot).
- Role-Based Access Control (RBAC, Slide 37):
  - Privileges are assigned to organizational roles rather than individual users; users are then assigned to roles.
  - Roles can be granted to users AND to other roles, forming inheritance chains:
    - `create role teaching_assistant;`
    - `create role instructor;`
    - `grant teaching_assistant to instructor;` (instructor inherits all privileges of teaching_assistant)
    - `create role dean; grant instructor to dean; grant dean to Satoshi;`

## 3. Mandatory Access Control (MAC) for Multilevel Security (Slides 38--41)
- Motivation: DAC is all-or-nothing (a user either has a privilege or does not). Multilevel environments combine MAC with DAC by classifying data and users into security classes.
- Standard linear hierarchy of security classes: $\text{TS} \ge \text{S} \ge \text{C} \ge \text{U}$ (Top Secret $\ge$ Secret $\ge$ Confidential $\ge$ Unclassified).
- Bell-LaPadula Model (Slides 39--40):
  - Each subject $S$ (user, account, program) has a clearance $\text{class}(S)$; each object $O$ (relation, tuple, column, view, operation) has a classification $\text{class}(O)$.
  - Simple security property (no read up): subject $S$ is allowed read access to object $O$ ONLY IF $\text{class}(S) \ge \text{class}(O)$.
  - Star property / $*$-property (no write down): subject $S$ is allowed write access to object $O$ ONLY IF $\text{class}(S) \le \text{class}(O)$.
- Multilevel relational schema (Slide 41):
  - Each attribute $A_i$ is paired with a classification attribute $C_i$, plus an optional tuple classification attribute $TC$ for the tuple as a whole:
  - $R(A_1, C_1, A_2, C_2, \dots, A_n, C_n, TC)$.

## 4. SQL Injection (Slides 42--46)
- Attacker injects a crafted string through an application that alters SQL statements sent to the database.
- Three types of SQL injection attacks (Slide 43):
  - 1. SQL Manipulation (most common): modifies an existing SQL command, e.g., adding a `WHERE` clause or expanding a query with set operations (`UNION`, `INTERSECTION`, `MINUS`).
  - 2. Code Injection: appends additional SQL statements to existing SQL statements.
  - 3. Function Call Injection: inserts a database function or operating system function call into an SQL statement.
- Classic Java vulnerability example (Slide 44):
  - Vulnerable code: `"select * from instructor where name = '" + name + "'"`.
  - Malicious input: `X' or 'Y' = 'Y` -> evaluates `select * from instructor where name = 'X' or 'Y' = 'Y'` (always TRUE, leaking all instructor rows).
- Defense (Slide 45): use Prepared Statements (parameterized queries) so query structure is fixed and user input is treated strictly as data, never executable SQL code:
  - `String sql = "SELECT * FROM instructor WHERE name = ?";`
  - `PreparedStatement pstmt = connection.prepareStatement(sql);`
  - `pstmt.setString(1, name);`
  - `ResultSet rs = pstmt.executeQuery();`
- Testing web app vulnerability via URL parameters (Slide 46):
  - Normal URL `sample.jsp?param1=9` vs. modified `sample.jsp?param1=9 AND 1=1`. If both return identical output, the app executed the injected `AND 1=1` and is vulnerable to SQL injection.

## 5. Flow Control, Covert Channels, and Data Encryption (Slides 47--49)
- Flow control (Slide 47):
  - Regulates the distribution or flow of information among accessible objects.
  - A flow from object $X$ to object $Y$ occurs when a program reads values from $X$ and writes values into $Y$.
  - Checks that information does not flow explicitly or implicitly into less-protected objects.
  - Simplest flow policy: two classes, Confidential (C) and Non-confidential (N), allowing all flows EXCEPT C $\to$ N.
- Covert channels (Slide 48):
  - A pathway allowing information to transfer from a higher classification level to a lower classification level through improper/implicit means that violate security policy.
- Data encryption (Slide 49):
  - Used to keep data secure in an insecure environment when database authorization alone is insufficient; transforms data into unreadable form with an encryption key and recovers it with a decryption key.
  - Three properties of a good encryption technique (Slide 49):
    - 1. Relatively simple for authorized users to encrypt and decrypt data.
    - 2. Scheme depends not only on the secrecy of the algorithm, but also on the secrecy of a parameter called the encryption key.
    - 3. Extremely difficult for an intruder to determine the encryption key.

## 6. Information Privacy (Slides 50--60, Baase Ch. 2)
- Three aspects of privacy (Slide 51):
  - 1. Freedom from intrusion (being left alone).
  - 2. Control of information about oneself.
  - 3. Freedom from surveillance (from being followed, tracked, watched, and eavesdropped on).
- Five categories of privacy threats (Slide 52):
  - 1. Intentional, institutional uses of personal information.
  - 2. Unauthorized use or release by insiders.
  - 3. Theft of information.
  - 4. Inadvertent leakage of information through negligence or carelessness.
  - 5. Our own actions.
- New technologies, new risks (Slides 53--54):
  - Higher speed, storage, and connectivity make collecting, searching, analyzing, storing, and distributing massive personal data cheap and fast across thousands of government and private databases.
  - People are often unaware data is collected; once online or in a database, data seems to last forever; individuals cannot directly protect it and must rely on organizations holding it.
- Seven principles for data collection and use (Slide 55):
  - 1. Inform people when personally identifiable information (PII) is collected, what is collected, and how it will be used.
  - 2. Collect only the data needed.
  - 3. Offer a way to opt out from mailing lists, advertising, third-party transfers, and other secondary uses.
  - 4. Keep data only as long as needed.
  - 5. Maintain accuracy of data and provide reasonable access for people to inspect and correct data stored about them.
  - 6. Protect security of data (from theft and accidental leaks), with stronger protection for sensitive data.
  - 7. Develop policies for responding to law enforcement requests for data.
- Privacy by design (Slide 56): consider privacy early during database design and implementation so privacy protection features are built in.
- Four diverse privacy topics (Slides 57--60):
  - 1. Marketing, personalization, and consumer dossiers: targeted marketing by businesses, political parties, and organizations to find/retain customers, members, or voters, advertise, and set pricing/discounts; consumers often unaware of full collection.
  - 2. Location tracking: GPS, cell phones, and smartphones add detailed current location and past movement history to existing personal data pools.
  - 3. Stolen and lost data:
    - Four methods criminals use to steal personal data: hacking computer systems, stealing computers/disks, buying or requesting records under false pretenses, and bribing employees.
    - Organizations have legal and ethical responsibility to anticipate risks and implement strong security measures.
    - Federal laws imposing penalties for improper disclosure: HIPAA (Health Insurance Portability and Accountability Act — medical organizations) and the Privacy Act (government agencies).
  - 4. Privacy-Preserving Data Mining and Data Integration:
    - Mined patterns/knowledge must not reveal private information.
    - Data integrated from multiple sources must not reveal private information.

## 7. Relationship Between Information Security and Information Privacy (Slides 61--63)
- Information security: technology protecting a system from unauthorized use (authentication of users, information encryption, access control, firewall policies, intrusion detection).
- Information privacy: examines how well the use of personal information acquired about a user conforms to explicit or implicit assumptions regarding that use.
- End-user's two perspectives on privacy (Slide 62): preventing storage of personal information vs. ensuring appropriate use of personal information.
- Four summary takeaways (Slide 63):
  - Privacy is the ability of individuals to control the terms under which their personal information is acquired and used.
  - Security involves technology to ensure that information is appropriately protected.
  - Security is a building block for privacy to exist.
  - Privacy involves mechanisms to support compliance with basic principles and explicitly stated policies.

## 8. Supplementary Textbook Reference (Silberschatz Ch. 4.7 & Ch. 9.8--9.9)
Keep handy if an open-book question asks for Silberschatz-specific details beyond the slides:
- SQL `REVOKE ... CASCADE` (default) vs. `RESTRICT` (cancels revoke if dependent grants exist).
- Application attacks: XSS (malicious client-side JavaScript; defend via HTML escaping/sanitization) and CSRF (forged authenticated browser requests; defend via anti-CSRF tokens and re-auth).
- Cryptography: symmetric (AES, fast bulk data, key distribution problem) vs. asymmetric / public-key ($E_i$ public, $D_i$ private; confidentiality encrypts with receiver $E_2$, digital signature encrypts with sender $D_1$ for authenticity/nonrepudiation; CA digital certificates prevent MITM); salting prevents dictionary attacks on small domains.
- Privacy linkage attacks: stripping explicit identifiers (name/SSN) fails when quasi-identifiers (`DOB + ZIP`) uniquely re-identify individuals; mitigate via generalization/coarsening and suppression.
