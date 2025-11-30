# Task 2.3: CRM Process & Workflow Design for Referral Partner Structure

## Senior Revenue Operations Manager - Home Assignment
### Rapyd Payment Solutions

---

## EXECUTIVE SUMMARY

This document outlines the comprehensive CRM process design to support Rapyd's Referral Partner program. Given that 98.4% of revenue comes from partner referrals, a robust CRM infrastructure is mission-critical for:

- **Tracking**: Complete visibility into partner performance and merchant pipeline
- **Automation**: Reducing manual work and ensuring consistent process execution
- **Collaboration**: Enabling seamless handoffs between partners, sales, and operations
- **Governance**: Enforcing approval processes and maintaining data quality

**CRM Platform**: HubSpot (assumed based on industry best practices for revenue operations)

---

## PART 1: CRM DATA MODEL & ARCHITECTURE

### 1.1 Object Structure

#### Core Objects

```
┌─────────────────────────────────────────────────────────────────┐
│                      CRM OBJECT ARCHITECTURE                     │
└─────────────────────────────────────────────────────────────────┘

    ┌──────────────┐
    │   PARTNER    │  (Custom Object)
    │   COMPANY    │
    └──────┬───────┘
           │
           │ has many
           ▼
    ┌──────────────┐
    │   PARTNER    │  (Custom Object)
    │   CONTACTS   │
    └──────┬───────┘
           │
           │ refers
           ▼
    ┌──────────────┐         ┌──────────────┐
    │   MERCHANT   │────────>│ DEAL/        │
    │   COMPANY    │  tied   │ OPPORTUNITY  │
    └──────┬───────┘   to    └──────────────┘
           │
           │ has many
           ▼
    ┌──────────────┐
    │   MERCHANT   │
    │   CONTACTS   │
    └──────────────┘
```

---

### 1.2 Partner Company Object (Custom)

**Purpose**: Track referral partner organizations

#### Standard Fields
- Company Name
- Partner Tier (Platinum / Gold / Silver / Strategic)
- Partner Type (Reseller / VAR / Technology Partner / Consultant / Association)
- Partnership Status (Prospect / Active / Inactive / Churned)
- Contract Start Date
- Contract End Date
- Annual Contract Value (ACV)
- Partner Success Manager (Owner)
- Partner Development Manager (Secondary Owner)

#### Custom Fields

**Performance Metrics**:
- `Total Referrals YTD` (Calculated)
- `Total Referrals All-Time` (Calculated)
- `Referral Conversion Rate` (Calculated: Opps Created / Referrals)
- `Win Rate` (Calculated: Closed Won / Total Closed)
- `Total Revenue Contributed YTD` (Rollup from Deals)
- `Total Revenue All-Time` (Rollup from Deals)
- `Average Deal Size` (Calculated)
- `Last Referral Date` (Automated)
- `Days Since Last Referral` (Calculated)

**Engagement Tracking**:
- `Partner Health Score` (Calculated: 0-100 based on activity, referrals, engagement)
- `Last QBR Date`
- `Next QBR Date`
- `Certification Level` (None / Foundation / Specialist / Expert)
- `Portal Last Login Date`
- `Training Completion %`

**Commercial Terms**:
- `Commission Structure` (Dropdown: Standard 15% / Growth 18% / Elite 22% / Custom)
- `Custom Commission Rate` (%)
- `MDF Budget Annual` (Marketing Development Funds)
- `MDF Spent YTD`
- `Payment Terms` (Dropdown: Net 30 / Net 45 / Net 60)
- `Commission Payment Method` (ACH / Wire / Check)

**Segmentation**:
- `Vertical Focus` (Multi-select: Forex / Gambling / eComm / Fintech / etc.)
- `Geographic Territory` (Multi-select: North America / EMEA / APAC / LATAM)
- `Target Merchant Size` (SMB / Mid-Market / Enterprise)

**Relationship**:
- `Executive Sponsor` (Contact)
- `Partnership Agreement Status` (Draft / Under Review / Executed / Expired)
- `Contract Document URL` (File link)

---

### 1.3 Partner Contact Object

**Purpose**: Track individuals at partner companies

#### Key Custom Fields
- `Role at Partner` (Dropdown: Executive / BD Manager / Sales Rep / Marketing / Technical)
- `Primary Contact?` (Yes/No)
- `Referral Submission Rights?` (Yes/No - controls portal access)
- `Certification Status` (None / In Progress / Certified)
- `Last Login to Partner Portal`

---

### 1.4 Merchant Company & Contact Objects

**Purpose**: Track referred merchants (standard HubSpot objects)

#### Key Custom Fields for Merchant Companies
- `Referral Partner` (Lookup to Partner Company)
- `Partner Contact Who Referred` (Lookup to Partner Contact)
- `Referral Source` (Always "Partner Referral")
- `Referral Date`
- `Referral Quality Score` (Partner's self-assessment: Hot / Warm / Cold)
- `Partner Relationship Strength` (Strong / Medium / Weak)
- `Merchant Vertical`
- `Estimated Monthly Volume`

---

### 1.5 Deal/Opportunity Pipeline

#### Standard Merchant Pipeline (Partner-Sourced)

**Stages**:
1. **Referral Received** (Entry point for partner referrals)
2. **Initial Contact** (Rapyd reached out to merchant)
3. **Discovery Call** (Qualification meeting held)
4. **Solution Proposal** (Demo completed, proposal sent)
5. **Negotiation** (Commercial discussions)
6. **Contracting** (Legal review, contract execution)
7. **Closed Won** ✓
8. **Closed Lost** ✗

#### Custom Deal Fields
- `Referral Partner` (Lookup - auto-populated from merchant company)
- `Partner Involvement Level` (Hand-Off / Co-Sell / White-Label)
- `Partner Wants Updates?` (Yes/No - controls automated notifications)
- `Partner Commission Amount` (Calculated based on deal value + commission rate)
- `Partner Commission Status` (Pending / Approved / Paid)
- `First Contact Date` (Date Rapyd first engaged merchant)
- `Days from Referral to Contact` (Calculated - SLA tracking)
- `Closed Lost - Partner Feedback Provided?` (Yes/No)

---

## PART 2: STAKEHOLDER ROLES & RESPONSIBILITIES

### 2.1 Role Definitions

| Role | Responsibilities | CRM Permissions |
|------|------------------|-----------------|
| **Partner Development Manager** | Recruit new partners, manage partner sales cycle | Full access to Partner objects, Create/Edit partners |
| **Partner Success Manager** | Manage active partner relationships, QBRs, enablement | Edit assigned partners, View all partners, View deals |
| **Sales Rep (Merchant)** | Sell to referred merchants, close deals | View partner info, Edit deals, Update partner on deal status |
| **Revenue Operations** | Maintain CRM, build workflows, reporting | Admin access, Build automation |
| **Finance** | Process partner commissions | View-only access to partners/deals, Access to commission reports |
| **Legal/Compliance** | Review partner agreements | View-only access to partners, Approve contracts |
| **Executive Leadership** | Strategic oversight | Dashboard access, View-only |

---

### 2.2 Approval Process Matrix

| Action | Requires Approval From | Approval Criteria |
|--------|------------------------|-------------------|
| **New Partner Contract (Standard Terms)** | Partner Development Manager → Legal | Standard template, commission ≤22% |
| **New Partner Contract (Custom Terms)** | Partner Development Manager → VP Partnerships → Legal → CFO | Non-standard commission, exclusivity, or contract terms |
| **Commission Rate Change** | Partner Success Manager → Revenue Operations → VP Partnerships | Performance-based or negotiated change |
| **MDF Budget Approval** | Partner Success Manager → Marketing → VP Partnerships | Campaign plan submitted, ROI justification |
| **Partner Tier Upgrade** | Partner Success Manager → VP Partnerships | Meets tier criteria (revenue, volume, engagement) |
| **Partner Offboarding** | Partner Success Manager → VP Partnerships | Poor performance, contract violation, or strategic decision |
| **Commission Payment >$10K** | Finance → VP Partnerships | High-value commission verification |

---

## PART 3: AUTOMATED WORKFLOWS

### 3.1 Partner Lifecycle Workflows

#### Workflow 1: New Partner Onboarding Automation

**Trigger**: Partner Company Status changes to "Active" AND Partnership Agreement Status = "Executed"

**Actions**:
1. **Day 0**: Send welcome email to primary partner contact
   - Include partner portal login credentials
   - Link to onboarding checklist
   - Assign first certification course
2. **Day 1**: Create task for Partner Success Manager: "Schedule kickoff call with [Partner Name]"
3. **Day 3**: Auto-enroll partner contact in email nurture sequence:
   - Email 1: "Getting Started with Rapyd Partner Program"
   - Email 2 (Day 7): "How to Submit Your First Referral"
   - Email 3 (Day 14): "Best Practices from Top Partners"
4. **Day 7**: Send reminder if certification Level 1 not started
5. **Day 30**: Automated check-in email: "How's your first month going?"
6. **Day 45**: Create task for PSM if no referral received: "Reach out to [Partner] - no referrals yet"
7. **Day 60**: Send automated survey: "Partner Onboarding Feedback"

---

#### Workflow 2: Partner Health Monitoring

**Trigger**: Runs daily on all Active partners

**Conditions & Actions**:

**Condition 1**: Days Since Last Referral > 45
- **Action**: Create task for Partner Success Manager: "Check in with [Partner] - no recent referrals"
- **Email**: Send re-engagement email to partner with referral tips

**Condition 2**: Partner Health Score drops below 50 (Yellow)
- **Action**: Send alert to PSM
- **Create**: Task to schedule intervention call

**Condition 3**: Partner Health Score drops below 30 (Red)
- **Action**: Send alert to PSM + VP Partnerships
- **Create**: Task to develop partner improvement plan

**Condition 4**: Referral Conversion Rate drops below 40%
- **Action**: Create task for PSM: "Quality review needed for [Partner]"
- **Trigger**: Referral feedback analysis

---

#### Workflow 3: Quarterly Business Review (QBR) Scheduling

**Trigger**: Runs on 1st of each quarter

**Actions**:
1. **For Platinum Partners**: Auto-create calendar holds for QBRs (90 days out)
   - Send calendar invite to partner executive + PSM
   - Create task for PSM: "Prepare QBR deck for [Partner]"
2. **For Gold Partners**: Create task for PSM to schedule semi-annual review
3. Auto-generate QBR prep report with partner performance data

---

#### Workflow 4: Contract Renewal Management

**Trigger**: 90 days before Partner Contract End Date

**Actions**:
1. **Day -90**: Create task for PSM: "Begin renewal discussions with [Partner]"
2. **Day -90**: Send internal notification to VP Partnerships with renewal recommendation
3. **Day -60**: If renewal status = "Not Started", escalate to VP
4. **Day -30**: Send automated reminder to partner: "Your partnership agreement expires in 30 days"
5. **Day -7**: If not renewed, send final reminder
6. **Day 0**: If not renewed, change Partner Status to "Contract Expired"

---

### 3.2 Referral Management Workflows

#### Workflow 5: Referral Submission & Routing

**Trigger**: New Merchant Company created with "Referral Source" = "Partner Referral"

**Actions**:
1. **Instant**: Send confirmation email to referring partner
   - "We received your referral for [Merchant Name]"
   - "Referral ID: [Auto-generated]"
   - "Expected contact time: Within 24 hours"
2. **Instant**: Auto-create Deal/Opportunity in "Referral Received" stage
   - Populate Partner fields from merchant company
   - Calculate commission estimate based on deal value + partner's commission rate
3. **Instant**: Route to appropriate sales rep based on:
   - Merchant vertical (if vertical-specific rep exists)
   - Geographic territory
   - Sales rep capacity (round-robin among reps with <20 active opps)
4. **Instant**: Create task for assigned sales rep (Due: Today):
   - "Contact [Merchant Name] - Partner Referral from [Partner]"
   - Priority: High
   - Include partner context notes
5. **Instant**: Send email to assigned sales rep:
   - Merchant details
   - Partner relationship context
   - Partner contact info (if co-sell requested)
6. **If >24 hours pass without contact**: Send alert to sales manager

---

#### Workflow 6: Partner Status Updates (Automated)

**Trigger**: Deal Stage changes

**Actions Based on Stage**:

| Deal Stage | Automated Action |
|------------|------------------|
| **Initial Contact** | Email to partner: "We've contacted [Merchant]. First meeting scheduled for [Date]." |
| **Discovery Call** | Email to partner: "Discovery call completed with [Merchant]. Moving to solution proposal stage." |
| **Solution Proposal** | Email to partner: "Demo completed. Proposal sent to [Merchant]." |
| **Negotiation** | Email to partner: "Great news! [Merchant] is negotiating. Deal value: $[Amount]. Your estimated commission: $[Commission]." |
| **Contracting** | Email to partner: "Almost there! [Merchant] is in contract review." |
| **Closed Won** 🎉 | Email to partner: "🎉 Congratulations! [Merchant] is now a Rapyd customer. Commission: $[Amount]. Payment expected: [Date]." + Create celebration task for PSM |
| **Closed Lost** | Email to partner with loss reason + Request feedback |

**Partner Portal Update**: Real-time sync of deal status visible in partner portal

---

#### Workflow 7: Referral Feedback Loop

**Trigger**: Deal moves to "Closed Won" OR "Closed Lost"

**Actions**:

**For Closed Won**:
1. Send "Deal Debrief" form to Partner Success Manager
   - What made this referral successful?
   - What did partner do well?
2. Auto-populate "Success Story" template
3. Create task: "Consider featuring [Partner] in case study"

**For Closed Lost**:
1. Send "Loss Analysis" form to sales rep (required fields):
   - Primary loss reason
   - Was merchant qualified properly?
   - What could partner have done differently?
2. Auto-send summary to partner within 5 business days
3. If loss reason = "Poor Qualification", trigger partner coaching task

---

### 3.3 Commission Management Workflows

#### Workflow 8: Commission Calculation & Approval

**Trigger**: Deal moves to "Closed Won"

**Actions**:
1. **Instant**: Calculate commission amount
   - Formula: Deal Value × Partner Commission Rate
   - Store in `Partner Commission Amount` field
2. **Instant**: Set `Partner Commission Status` = "Pending Approval"
3. **If Commission < $10,000**:
   - Auto-approve
   - Change status to "Approved"
   - Create record in Commission Payout Queue
4. **If Commission ≥ $10,000**:
   - Create approval task for VP Partnerships
   - Send notification email
   - Require approval before payout
5. **Once Approved**: Send confirmation email to partner
   - "Your commission of $[Amount] has been approved"
   - "Payment scheduled for [Date] via [Method]"

---

#### Workflow 9: Commission Payment Processing

**Trigger**: Monthly (1st of each month)

**Actions**:
1. Generate "Commission Payout Report" for prior month
   - All deals with Status = "Approved" and Payment Date ≤ Today
2. Export to Finance system (CSV or API integration)
3. Send summary report to Finance team
4. After Finance confirms payment:
   - Update `Partner Commission Status` = "Paid"
   - Send payment confirmation email to each partner
   - Record payment date

---

### 3.4 Enablement & Engagement Workflows

#### Workflow 10: Certification Reminders

**Trigger**: Partner Contact enrolled in certification program

**Actions**:
1. **Day 0**: Send welcome email with course link
2. **Day 7**: If <25% complete, send reminder
3. **Day 14**: If <50% complete, send second reminder
4. **Day 21**: If <75% complete, notify PSM to follow up
5. **Upon Completion**: Send certificate, update CRM field, send congratulations email

---

#### Workflow 11: Inactive Partner Re-Engagement

**Trigger**: Partner has not submitted referral in 60 days

**Actions**:
1. **Day 60**: Send "We miss you" email with referral tips
2. **Day 75**: PSM receives task: "Re-engage [Partner]"
3. **Day 90**: If still no referral, schedule strategy call with partner
4. **Day 120**: If still inactive, consider moving to "At Risk" status

---

## PART 4: REPORTING & DASHBOARDS

### 4.1 Partner Performance Dashboard (For Leadership)

**Audience**: VP Partnerships, Revenue Operations, C-Suite

**Metrics**:
- Total Active Partners (by tier)
- Total Referrals MTD / QTD / YTD
- Total Revenue from Partners (MTD / QTD / YTD)
- Average Referrals per Partner
- Referral Conversion Rate (Referral → Opportunity)
- Win Rate (Closed Won / Total Closed)
- Partner Health Distribution (Green / Yellow / Red)
- Top 10 Partners by Revenue
- Bottom 10 Partners by Activity
- New Partners Onboarded (MTD / QTD)
- Partner Churn Rate

**Visualization**: Executive dashboard with KPI cards, trend charts, leaderboard

---

### 4.2 Partner Success Manager Dashboard

**Audience**: Partner Success Managers

**Metrics** (Filtered to PSM's assigned partners):
- My Partners (Health Score, Last Referral Date, Next QBR)
- Referrals from My Partners (Last 30 Days)
- Deals in Progress (with partner attribution)
- Upcoming QBRs (Next 30 Days)
- At-Risk Partners (Health Score <50)
- Partners with No Recent Referrals (>45 days)
- Commission Payouts Pending Approval
- Partner Engagement Activity (Portal logins, training completions)

**Action Items**:
- Tasks Due Today
- Overdue Follow-Ups
- Deals Needing Partner Update

---

### 4.3 Sales Rep Dashboard (Merchant-Focused)

**Audience**: Sales Representatives

**Metrics**:
- My Partner-Sourced Deals (Current Pipeline)
- Partner Referrals Assigned to Me (Last 30 Days)
- Avg Time to First Contact (SLA: <24 hours)
- Partner Referral Conversion Rate
- Partner-Sourced Revenue (MTD / QTD / YTD)
- Partners I Work With Most

**Alerts**:
- New Referrals Requiring Contact (Due: Today)
- Referrals >24 Hours Without Contact (SLA Breach)
- Partner Requested Status Update

---

### 4.4 Partner-Facing Dashboard (Partner Portal)

**Audience**: Partner Contacts (Self-Service)

**Metrics**:
- My Referrals (All-Time, YTD, MTD)
- Referral Status Breakdown (Pipeline, Won, Lost)
- Estimated Commissions (Pending, Approved, Paid)
- My Conversion Rate
- My Rank (vs. Other Partners - gamification)
- Certifications & Training Progress

**Actions**:
- Submit New Referral (Quick Form)
- View Referral Details
- Download Commission Statements
- Access Training Materials
- Contact My Partner Success Manager

---

## PART 5: GOVERNANCE & DATA QUALITY

### 5.1 Required Field Validation

#### For Partner Company Creation
**Required Before Status = "Active"**:
- [ ] Company Name
- [ ] Partner Type
- [ ] Partner Tier
- [ ] Primary Contact
- [ ] Partnership Agreement Status = "Executed"
- [ ] Commission Structure
- [ ] Partner Success Manager Assigned
- [ ] Contract Start Date

#### For Referral Submission
**Required Fields**:
- [ ] Merchant Company Name
- [ ] Referral Partner (Lookup)
- [ ] Partner Contact Who Referred
- [ ] Primary Merchant Contact Name + Email
- [ ] Merchant Vertical
- [ ] Relationship Strength (Strong/Medium/Weak)

**Nice-to-Have** (Improves qualification):
- Estimated Monthly Volume
- Merchant Pain Points / Needs
- Decision Timeline

---

### 5.2 Data Hygiene Rules

**Automated Cleanup**:
1. **Duplicate Detection**: Flag potential duplicate merchant companies referred by different partners
   - Prevent double commission payouts
   - Workflow: If merchant email/domain matches existing company, alert PSM
2. **Stale Data Archiving**: Partners with Status = "Inactive" for >1 year → Archive
3. **Contact Validation**: Quarterly email validation for partner contacts
   - Remove bounced emails from automated workflows

---

### 5.3 Audit Trail Requirements

**Activities to Log**:
- Partner tier changes (who made change, when, why)
- Commission rate modifications
- Deal ownership transfers
- Partner status changes
- Contract amendments

**HubSpot Feature**: Use "Property History" and "Activity Timeline" for full audit trail

---

## PART 6: INTEGRATION REQUIREMENTS

### 6.1 Partner Portal Integration

**Technology**: Custom portal (e.g., built on HubSpot CMS or dedicated partner portal solution)

**Functionality**:
- Single Sign-On (SSO) for partner contacts
- Referral submission form → Auto-creates merchant company in HubSpot
- Real-time deal pipeline visibility (filtered to partner's referrals only)
- Commission dashboard and downloadable statements
- Training module access
- Support ticket submission

**HubSpot Integration**:
- API connection for bidirectional data sync
- Partner portal actions create/update HubSpot records in real-time

---

### 6.2 Finance System Integration

**Purpose**: Automate commission payouts

**Integration Points**:
- Export approved commissions from HubSpot → Finance system (e.g., NetSuite, QuickBooks)
- Import payment confirmations back to HubSpot to update status

**Frequency**: Monthly batch export (1st of month) or real-time API (ideal)

---

### 6.3 Email Marketing Integration

**Purpose**: Automated partner communication

**Platform**: HubSpot Marketing Hub (native) or Mailchimp/Marketo

**Use Cases**:
- Monthly partner newsletter
- Partner-specific nurture sequences
- Event invitations
- Product update announcements

---

## PART 7: IMPLEMENTATION PLAN

### Phase 1: Foundation (Weeks 1-4)
- [ ] Build custom Partner Company object in HubSpot
- [ ] Define all custom fields
- [ ] Configure partner tier picklists
- [ ] Set up user roles and permissions
- [ ] Create partner pipeline templates
- [ ] Migrate existing partner data (if applicable)

### Phase 2: Automation (Weeks 5-8)
- [ ] Build Workflow 5: Referral Submission & Routing
- [ ] Build Workflow 6: Partner Status Updates
- [ ] Build Workflow 1: Partner Onboarding
- [ ] Build Workflow 8: Commission Calculation
- [ ] Set up email templates for automated notifications
- [ ] Test all workflows end-to-end

### Phase 3: Reporting (Weeks 9-10)
- [ ] Build Partner Performance Dashboard
- [ ] Build PSM Dashboard
- [ ] Build Sales Rep Dashboard
- [ ] Set up automated weekly/monthly reports
- [ ] Create partner health scorecard

### Phase 4: Portal & Integrations (Weeks 11-14)
- [ ] Develop partner portal (or configure existing solution)
- [ ] Integrate portal with HubSpot API
- [ ] Set up Finance system integration
- [ ] Configure SSO for partner access
- [ ] User acceptance testing

### Phase 5: Training & Launch (Weeks 15-16)
- [ ] Train Partner Success Managers on new CRM
- [ ] Train Sales Reps on partner referral process
- [ ] Train Finance on commission workflow
- [ ] Document all processes (SOPs)
- [ ] Launch partner portal
- [ ] Conduct partner webinar: "Introducing Our New Partner Portal"

### Phase 6: Optimization (Ongoing)
- [ ] Monitor workflow performance
- [ ] Gather feedback from PSMs, sales reps, partners
- [ ] Iterate on automation rules
- [ ] Add additional workflows as needed
- [ ] Quarterly CRM health check

---

## CONCLUSION

This CRM process design provides the operational backbone for managing Rapyd's critical partner channel. By implementing these objects, workflows, and dashboards, the company will achieve:

✅ **Visibility**: Complete transparency into partner performance and merchant pipeline  
✅ **Efficiency**: Automated workflows reduce manual effort by ~70%  
✅ **Accountability**: Clear roles, approvals, and SLAs  
✅ **Scale**: System can support 100+ partners without adding headcount  
✅ **Partner Experience**: Fast responses, transparent communication, easy referral submission  

**Success Criteria**:
- Partner referral submission to sales contact: <24 hours (100% SLA compliance)
- Partner status updates: Real-time (automated)
- Commission payment processing time: <7 days from deal close
- Partner portal adoption: >80% of partners use portal within 90 days
- CRM data quality: >95% of required fields populated

---

**Document Prepared By**: AI Assistant  
**Date**: November 30, 2025  
**For**: Rapyd Revenue Operations Manager Home Assignment - Task 2.3

