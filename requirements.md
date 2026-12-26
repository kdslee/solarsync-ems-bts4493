# Software Requirements Specification — SolarSync EMS
**Course:** BTS4493 Software Engineering  
**Topic:** System for a Solar Company to Manage Energy Records and Business Operations  

## Ahmad Hakimi Bin Samnudi (TG23107) — System Architecture & Electronics
### Functional Requirements
*(Hakimi to add FR here)*

### Non-Functional Requirement
*(Hakimi to add NFR here)*

## Lee Ket Woei (TG23095) — Software Developer & Database Engineer
### Functional Requirements
- **FR-03:** Automatically validate incoming 30-minute energy records against physical and loss thresholds (>6% loss or export exceeding DC input) and flag anomalies for review.
- **FR-04:** Compare internal check-meter export totals against imported TNB revenue meter statements, calculate variance (MWh and %), and export monthly settlement reports (CSV/PDF).

### Non-Functional Requirement
- **NFR-02:** Encrypt all telemetry and web data in transit (TLS 1.3), enforce Role-Based Access Control (RBAC), and maintain immutable audit logs for any manual edits to energy or billing records.
