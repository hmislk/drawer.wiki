Certainly. Below is a complete, repeatable **GitHub Wiki page draft** with full scripts and steps, based on our previous conversations:

---

# 🚀 Partitioning Large MySQL Tables with Full Migration and Index Restoration

This guide explains how to safely partition a large MySQL table (such as `BILL`) by year while preserving all necessary columns, ensuring your JPA/JSF application continues to function without modification. This method avoids foreign key constraints, which are unsupported in partitioned tables, but retains all foreign key **ID columns**.

---

## ✅ Steps Overview

1. Backup the existing table.
2. Create the partitioned table with the same structure.
3. Migrate the data.
4. Swap the tables.
5. Restore essential indexes.
6. Test and validate.

---

## ⚠️ Prerequisites

- MySQL 8.x
- Sufficient disk space for data duplication.
- Application downtime during the swap.

---

## 1️⃣ Backup and Preparation

### Rename the current table:
```sql
RENAME TABLE BILL TO BILL_old;
```

### Verify current tables:
```sql
SHOW TABLES LIKE 'BILL%';
```

Ensure you have:
```
BILL_old
```

---

## 2️⃣ Create the Partitioned Table

### Drop if already exists:
```sql
DROP TABLE IF EXISTS BILL_partitioned;
```

### Create the partitioned table:
```sql
CREATE TABLE BILL_partitioned (
  ID bigint NOT NULL,
  DTYPE varchar(31) DEFAULT NULL,
  APPROVEAT datetime DEFAULT NULL,
  BALANCE double DEFAULT NULL,
  BILLDATE date DEFAULT NULL,
  BILLTIME datetime DEFAULT NULL,
  BILLTYPE varchar(255) DEFAULT NULL,
  BILLERFEE double DEFAULT NULL,
  BOOKINGID varchar(255) DEFAULT NULL,
  CANCELLED tinyint(1) DEFAULT '0',
  CASHBALANCE double DEFAULT NULL,
  CASHPAID double DEFAULT NULL,
  CATID varchar(255) DEFAULT NULL,
  CHEQUEDATE date DEFAULT NULL,
  CHEQUEREFNO varchar(255) DEFAULT NULL,
  COMMENTS longtext,
  CREATEDAT datetime NOT NULL,
  CREDITCARDREFNO varchar(255) DEFAULT NULL,
  DEPTID varchar(255) DEFAULT NULL,
  DISCOUNT double DEFAULT NULL,
  DISCOUNTPERCENT double DEFAULT NULL,
  FREEVALUE double DEFAULT NULL,
  GRANTTOTAL double DEFAULT NULL,
  INSID varchar(255) DEFAULT NULL,
  INVOICEDATE date DEFAULT NULL,
  INVOICENUMBER varchar(255) DEFAULT NULL,
  NETTOTAL double DEFAULT NULL,
  PAIDAMOUNT double DEFAULT NULL,
  PAYMENTMETHOD varchar(255) DEFAULT NULL,
  PERFORMINSTITUTIONFEE double DEFAULT NULL,
  REACTIVATED tinyint(1) DEFAULT '0',
  REFUNDED tinyint(1) DEFAULT '0',
  RETIRECOMMENTS varchar(255) DEFAULT NULL,
  RETIRED tinyint(1) DEFAULT '0',
  RETIREDAT datetime DEFAULT NULL,
  SALEVALUE double DEFAULT NULL,
  SESSIONID varchar(255) DEFAULT NULL,
  STAFFFEE double DEFAULT NULL,
  TAX double DEFAULT NULL,
  TOTAL double DEFAULT NULL,
  APPROVEUSER_ID bigint DEFAULT NULL,
  BANK_ID bigint DEFAULT NULL,
  BATCHBILL_ID bigint DEFAULT NULL,
  BILLPACKEGE_ID bigint DEFAULT NULL,
  BILLEDBILL_ID bigint DEFAULT NULL,
  CANCELLEDBILL_ID bigint DEFAULT NULL,
  COLLECTINGCENTRE_ID bigint DEFAULT NULL,
  CREATER_ID bigint DEFAULT NULL,
  CREDITCOMPANY_ID bigint DEFAULT NULL,
  DEPARTMENT_ID bigint DEFAULT NULL,
  FROMDEPARTMENT_ID bigint DEFAULT NULL,
  FROMINSTITUTION_ID bigint DEFAULT NULL,
  FROMSTAFF_ID bigint DEFAULT NULL,
  INSTITUTION_ID bigint DEFAULT NULL,
  PATIENT_ID bigint DEFAULT NULL,
  PATIENTENCOUNTER_ID bigint DEFAULT NULL,
  PAYMENTSCHEME_ID bigint DEFAULT NULL,
  PAYMENTSCHEMEINSTITUTION_ID bigint DEFAULT NULL,
  PERSON_ID bigint DEFAULT NULL,
  REACTIVATEDBILL_ID bigint DEFAULT NULL,
  REFERENCEBILL_ID bigint DEFAULT NULL,
  REFERREDBY_ID bigint DEFAULT NULL,
  REFERRINGDEPARTMENT_ID bigint DEFAULT NULL,
  REFUNDEDBILL_ID bigint DEFAULT NULL,
  RETIRER_ID bigint DEFAULT NULL,
  STAFF_ID bigint DEFAULT NULL,
  TODEPARTMENT_ID bigint DEFAULT NULL,
  TOINSTITUTION_ID bigint DEFAULT NULL,
  TOSTAFF_ID bigint DEFAULT NULL,
  SEARIALNO bigint DEFAULT NULL,
  BACKWARDREFERENCEBILL_ID bigint DEFAULT NULL,
  FORWARDREFERENCEBILL_ID bigint DEFAULT NULL,
  SURGERYBILLTYPE varchar(255) DEFAULT NULL,
  PROCEDURE_ID bigint DEFAULT NULL,
  EDITEDAT datetime DEFAULT NULL,
  CATEGORY_ID bigint DEFAULT NULL,
  EDITOR_ID bigint DEFAULT NULL,
  HOSPITALFEE double DEFAULT NULL,
  PROFESSIONALFEE double DEFAULT NULL,
  CLAIMABLETOTAL double DEFAULT NULL,
  FROMWEBUSER_ID bigint DEFAULT NULL,
  TOWEBUSER_ID bigint DEFAULT NULL,
  CASHTRANSACTION_ID bigint DEFAULT NULL,
  SINGLEBILLITEM_ID bigint DEFAULT NULL,
  REFERANCECASHTRANSACTION_ID bigint DEFAULT NULL,
  PRIMARY KEY (ID, CREATEDAT)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4
PARTITION BY RANGE (TO_DAYS(CREATEDAT)) (
  PARTITION p2019 VALUES LESS THAN (TO_DAYS('2020-01-01')),
  PARTITION p2020 VALUES LESS THAN (TO_DAYS('2021-01-01')),
  PARTITION p2021 VALUES LESS THAN (TO_DAYS('2022-01-01')),
  PARTITION p2022 VALUES LESS THAN (TO_DAYS('2023-01-01')),
  PARTITION p2023 VALUES LESS THAN (TO_DAYS('2024-01-01')),
  PARTITION p2024 VALUES LESS THAN (TO_DAYS('2025-01-01')),
  PARTITION p2025 VALUES LESS THAN (TO_DAYS('2026-01-01')),
  PARTITION p_future VALUES LESS THAN MAXVALUE
);
```

---

## 3️⃣ Migrate the Data

Ensure no `NULL` values in `CREATEDAT`:
```sql
UPDATE BILL_old SET CREATEDAT = '2000-01-01' WHERE CREATEDAT IS NULL;
```

Copy data:
```sql
INSERT INTO BILL_partitioned SELECT * FROM BILL_old;
```

---

## 4️⃣ Swap the Tables

Rename the current `BILL` (if still exists):
```sql
RENAME TABLE BILL TO BILL_backup_old;
```

Activate the partitioned table:
```sql
RENAME TABLE BILL_partitioned TO BILL;
```

---

## 5️⃣ Restore Indexes

Recreate essential indexes (based on `SHOW INDEXES FROM BILL_old`):

```sql
CREATE INDEX FK_BILL_DEPARTMENT_ID ON BILL (DEPARTMENT_ID);
CREATE INDEX FK_BILL_TOINSTITUTION_ID ON BILL (TOINSTITUTION_ID);
CREATE INDEX FK_BILL_FROMINSTITUTION_ID ON BILL (FROMINSTITUTION_ID);
CREATE INDEX FK_BILL_APPROVEUSER_ID ON BILL (APPROVEUSER_ID);
CREATE INDEX FK_BILL_REFERENCEBILL_ID ON BILL (REFERENCEBILL_ID);
CREATE INDEX FK_BILL_PERSON_ID ON BILL (PERSON_ID);
CREATE INDEX FK_BILL_TOSTAFF_ID ON BILL (TOSTAFF_ID);
CREATE INDEX FK_BILL_CREATER_ID ON BILL (CREATER_ID);
CREATE INDEX FK_BILL_PATIENT_ID ON BILL (PATIENT_ID);
CREATE INDEX bill_SEARIALNO_idx ON BILL (SEARIALNO);
-- (Add all others as per your full list)
```

---

## 6️⃣ Validation

- Verify row counts:
  ```sql
  SELECT COUNT(*) FROM BILL;
  ```

- Check partition usage:
  ```sql
  SELECT PARTITION_NAME, TABLE_ROWS
  FROM INFORMATION_SCHEMA.PARTITIONS
  WHERE TABLE_NAME = 'BILL';
  ```

- Test application.

---

## 7️⃣ Cleanup (Optional)

After full confirmation:
```sql
DROP TABLE BILL_old;
DROP TABLE BILL_backup_old;
```

---

Would you like me to continue and complete this as a **Markdown file** for direct upload?