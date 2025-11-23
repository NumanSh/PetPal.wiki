---

### 📄 Page 4: `Risk_Management_Plan.md`
*Copy this to a page named "Risk Management Plan".*

```markdown
# Risk Management Plan

| ID | Risk Name | Description | Impact Owner | Prob (%) | Impact (L/M/H) | Risk Code | Mitigation Strategy | Status |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| 1 | **Pet Injury** | Pet gets injured while in Sitter's care. | Ops Manager | 10% | **High** | R-OPS-01 | Mandatory Insurance coverage; Vetted Sitters only. | Active |
| 2 | **Data Breach** | Leaking of Medical or Home address data. | CTO | 5% | **High** | R-SEC-01 | AES-256 Encryption; HIPAA-compliant storage . | Active |
| 3 | **Payment Fraud** | Stolen credit cards used for bookings. | Fin. Officer | 15% | Med | R-FIN-01 | Stripe Radar integration; 3D Secure auth. | Active |
| 4 | **AI Failure** | AI fails to match a Lost Pet correctly. | Lead Dev | 20% | Med | R-TEC-01 | Manual fallback review; Crowdsourcing. | Active |
| 5 | **User No-Show** | Sitter does not arrive for booking. | Ops Manager | 10% | Med | R-OPS-02 | GPS Check-in requirement; Escrow refunds. | Active |
| 6 | **Loc. Privacy** | Stalking via "Nearby Users" feature. | CTO | 5% | **High** | R-SEC-02 | Fuzz location data (show random 500m radius). | Active |
| 7 | **Server Outage** | SOS feature fails during downtime. | DevOps | 1% | **High** | R-TEC-02 | Multi-region redundancy; Offline SMS fallback. | Active |