# 04 — INTERNAL MANAGEMENT & OPERATIONAL STANDARDIZATION

## 1. Objective
Create a company operating system in which work continues reliably even when a particular manager or employee is absent. Responsibilities, records, approvals, reporting and follow-up must be clear and traceable.

The aim is not merely to introduce software. The operating workflow must be defined first; software should support the approved workflow.

## 2. Current working organization picture

Approximate total workforce: around 30 employees (**Needs verification**).

### Leadership roles reported
- **General Manager / Company President**
  - Sets company strategy, market-development direction, goals and plans.
  - Supervises company functions and organizational development.
  - Makes major management decisions.
- **Executive Manager 1 — Operations and Follow-up**
  - Oversees warehouse matters.
  - Follows up employees and operational notes / tasks.
  - Follows up customer orders and operational execution.
- **Executive Manager 2 — Finance and Accounting**
  - Manages finance and accounting activities.
  - Maintains / oversees the company database.
  - Follows customer and supplier accounts, cash inflows/outflows, receipts and payments.
- **Sales visitors / sales representatives**
  - Visit customers, present products and services, identify opportunities and follow up sales.

### Proposed functional map — not yet a confirmed formal department structure
The company’s current activities can be organized into these eight operational areas. This is a working classification, not proof that each area has a separate department head or independent team.

1. **General management / presidency:** strategic planning, major decisions, supervision and company development.
2. **Production / factory:** medical equipment manufacturing, cutting, welding, painting, assembly, packaging and product checks.
3. **Warehouse / inventory:** receiving, storage, stocktaking, recording inbound/outbound movements and stock control.
4. **Finance, accounting and database:** financial transactions, customer/supplier accounts, receipts, payments and financial reports.
5. **Sales and marketing:** customer visits, product/service presentation, lead acquisition, quotations and commercial follow-up.
6. **Technical services and repairs:** diagnostics, repair, maintenance, parts replacement and after-sales service.
7. **Projects and installation:** ambulance/laboratory outfitting, hospital oxygen systems, and solar/UPS installation.
8. **HR and administration:** employee records, attendance, office discipline, internal notices and daily coordination.

**Open organizational questions:** confirm actual reporting lines, team leaders, employee allocation, role overlaps and decision/approval authority. Do not represent this proposed map as an approved organization chart until management confirms it.

## 3. Current process observations (reported; verify in process mapping)
- A sales / finished-goods inventory program exists. The sales function records goods leaving as sales, reducing the recorded stock balance.
- The sales/inventory program is not currently described as the central company database.
- Warehouse stocktaking still requires direct manual involvement.
- A notebook / paper-based management process sends records to the company president, who then spends about one hour transferring or entering information into the main database.
- A proposed improvement is for each operational area to record daily consumption of parts and materials by selecting the item and entering the quantity used, then submitting a daily report to management.
- Desired outcome: timely department records, a current central database, daily management review and less dependence on one person's memory or manual data entry.

## 4. Target operating principles
1. Every transaction has a date, responsible person, item/customer/project reference, quantity/value where relevant, and approval where required.
2. Every material movement is recorded: receipt, issue, return, transfer, adjustment and write-off.
3. Material consumption is linked to a department, production order, job, project or approved purpose.
4. Separate requesting, approving, executing and verifying where practical.
5. Physical stock is reconciled against recorded stock on a defined schedule.
6. Department heads submit daily reports; management reviews exceptions and decisions.
7. Records are traceable; corrections are logged rather than silently overwriting history.
8. Access to financial, employee, customer and supplier information is limited by role.
9. Backups and recovery procedures are documented and tested.
10. No software workflow is treated as operational policy until management approves the process and responsibilities.

## 5. Priority workflows to document

### 5.1 Warehouse and inventory
- Purchase / receiving request and approval.
- Goods receipt and inspection.
- Item coding and storage location.
- Issue to production, projects, technical service or other approved purpose.
- Returns, transfers, damaged goods and stock adjustments.
- Physical stock count and reconciliation.
- Minimum / reorder levels and stock alerts.

### 5.2 Daily material consumption
- Employee selects department and job / production order.
- Employee selects item and enters quantity and unit.
- Supervisor checks and approves the record.
- Warehouse issues or reconciles the material movement.
- Daily department consumption report is generated.
- Finance / management receives the approved summary where relevant.
- Exceptions (unusual usage, missing items, negative stock) are flagged for review.

### 5.3 Production
- Production order and approved product specification.
- Bill of materials (BOM) and planned quantities.
- Material issue and actual consumption.
- Work stages: cutting, welding, painting, assembly, packaging.
- Quality inspection and nonconformity record.
- Finished-goods receipt into stock.
- Actual cost and material variance review.

### 5.4 Sales and delivery
- Lead / customer record.
- Customer requirement and quotation.
- Approval of price, discount and payment terms.
- Sales order and stock reservation.
- Dispatch / delivery confirmation.
- Invoice, receipt and customer account update.
- Warranty / after-sales follow-up where applicable.

### 5.5 Technical service and repair
- Service request and equipment identification.
- Initial inspection and diagnosis.
- Quotation and customer approval.
- Parts issue and repair record.
- Testing, handover and customer acceptance.
- Warranty terms and service follow-up.

### 5.6 Projects and installation
- Project request and scope.
- Site assessment and technical proposal.
- Budget, schedule and responsible project lead.
- Materials and equipment allocation.
- Installation / execution records.
- Testing, commissioning and handover.
- Project cost, completion and customer feedback.

### 5.7 Finance and accounting
- Receipts and payments with supporting documents.
- Customer and supplier balances.
- Cash and bank reconciliation.
- Expense approvals and budget controls.
- Monthly income, cost, cash-flow and receivable/payable reports.
- Role-based controls for creating, approving and reconciling transactions.

### 5.8 HR and administration
- Employee master records and role descriptions.
- Attendance and leave.
- Payroll inputs and approval.
- Training and performance reviews.
- Internal notices, asset assignment and exit procedures.

## 6. Daily department report
- Date:
- Department / functional area:
- Prepared by:
- Work completed:
- Materials/items received:
- Materials/items consumed or issued:
- Sales / orders / projects / services handled:
- Problems, delays or incidents:
- Decisions / approvals required:
- Supporting document references:
- Next day's priorities:

## 7. Management end-of-day review
Each functional area submits its daily report before the agreed cut-off time. The company president / assigned manager reviews:
- Work completed versus plan.
- Sales, deliveries and customer commitments.
- Materials consumed and stock exceptions.
- Cash / receipts / payments requiring review.
- Project and service delays.
- Decisions needed and assigned action owners.

The review should focus on exceptions and decisions, not require the president to re-enter every department's raw data manually.

## 8. Process register
| Process | Current method | Problem / risk | Proposed control | Responsible role | Priority |
|---|---|---|---|---|---|
| Warehouse stocktaking | Manual involvement reported | Dependence on individual; delayed visibility | Scheduled counts, transaction logs and reconciliation | Warehouse lead (to confirm) | High |
| Department material consumption | Paper / manual process; details to verify | Consumption may not be timely or traceable | Daily item-and-quantity issue/consumption record | Department supervisor + warehouse | High |
| Daily department reporting | Paper / manual process; details to verify | Management visibility delayed | Standard daily reports with deadline and review | Functional leads | High |
| Management data entry | Notebook records later entered into database | About one hour of management time reported | Enter once at source; approval and automated summary | Process owner to confirm | High |
| Finished-goods sales / stock | Existing sales and inventory program | Integration with central database unclear | Document system, reconcile movements and define integration | Sales + warehouse + finance | High |
| Production costing / BOM | To be mapped | Product cost and material variance may be unclear | Approved BOM, actual consumption and variance review | Production + finance | Medium |
| Repair warranty tracking | Warranty reported; records to verify | Unclear obligations and follow-up | Service case and warranty register | Technical service lead | Medium |
| Project control | To be mapped | Scope, cost and handover evidence may be inconsistent | Project file, budget, schedule and acceptance checklist | Project lead | Medium |

## 9. Initial KPIs
Set a baseline before setting numeric targets.
- Inventory record accuracy.
- Percentage of material movements recorded on the same day.
- Department daily-report submission rate.
- Number and value of undocumented stock adjustments.
- Production material variance against BOM.
- On-time delivery rate.
- Quotation response time and conversion rate.
- Repair turnaround time and repeat-repair rate.
- Project completion against schedule and budget.
- Monthly financial close / reporting completion.
- Overdue customer receivables and supplier payables.

## 10. Implementation sequence
1. Map actual roles, reporting lines and approval limits.
2. Observe and document current warehouse, sales, production and finance processes.
3. Establish item codes, units of measure and stock locations.
4. Pilot daily material issue/consumption records in one operational area.
5. Reconcile the pilot records against physical stock and existing sales/inventory program.
6. Standardize daily department reports and management review.
7. Extend only after the pilot is accurate and practical.
8. Define central database requirements and integration after the process is proven.

## 11. Standards and compliance
Assess applicability before claiming compliance. ISO 9001 may be relevant to a quality-management system. ISO 13485 may be relevant depending on the company's medical-device activities and regulatory scope. Do not claim certification or regulatory compliance unless formally obtained and documented.

## 12. Confidentiality and controls
- Store only information appropriate for the repository's access level.
- Do not add passwords, API keys, personal employee records, customer confidential documents, bank details or sensitive contracts.
- Public repository content must be treated as publicly visible. Detailed internal finance, staff, customer and operational-security information belongs in an appropriately restricted system.
