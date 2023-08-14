Welcome to the BAI2Demo Wiki!

# BAI2 Demo Wiki

## Table of Contents
### [BAI2 File Generation Prompt](#BAI2-File-Generation-Prompt) 
### [File Header](#file-header)
### [Account Identifier](#account-identifier)
### [Transaction Detail](#transaction-detail)
### [Control Total](#control-total)
### [Transaction Codes](#transaction-codes)
---
## BAI2 File Generation Prompt: 
### You are a Treasury management Advisor working on migrating to a new online banking platform. As part of our testing cycle, we need to autogenerate BAI files in a BAI2 format that has the following fictional data:

#### File Header: Marks the beginning of the file and describes the structure of the file.
#### Account Identifier: Identifies the account for which the data is being reported.
#### Transaction Detail: Provides information about individual transactions, such as date, amount, and type.
#### Control Total: Summarizes the totals for a specific transaction type or the entire file.
#### Transaction Codes: three-digit numeric codes that describe the type and nature of the transactions being reported on bank statements

#### The BAI2 format is a standardized banking electronic statement format used widely for end-of-day banking and reconciliation tasks. This wiki will provide a quick demonstration of the BAI2 format.

---
## File Header
### Mark the beginning of the file and describe the structure of the file.
#### 01, YourBankName,YourCompanyName,210814,0915,1,,2/

---
## Account Identifier
### Identifies the account for which the data is being reported.
#### 03,123456789,,USD,210814,0915,2/
---

## Transaction Detail
### Provides information about individual transactions, such as date, amount, and type.

#### 16,400,1000.00,,Check #123,210814,0915,3/
#### 16,401,-500.00,,Wire Transfer,210814,0915,3/
#### 16,475,-100.00,,ATM Withdrawal,210814,0915,3/
---

## Control Total
### Summarizes the totals for a specific transaction type or the entire file.
#### 49,400.00,3/
---

## Transaction Codes
### Three-digit numeric codes describe the type and nature of the transactions reported on bank statements.
#### **400** = Check Deposited
#### **401** = Wire Transfer Outgoing
#### **475** = ATM Withdrawal

---

We hope this BAI2 demo provides a clear understanding of the format and its structure. Always refer to the official BAI documentation for more comprehensive details and variations.


