# Travel Application Documentation (Template Version 1)

## Overview
The Travel Application is a web-based system built in Classic ASP that manages employee travel requests, approvals, and reimbursements within the university portal framework.

## Basic Information
- **Application Name:** Travel
- **Location:** `/apps/travel/`
- **Primary Entry Point:** `index.asp`
- **Framework:** Classic ASP with Portal Framework integration
- **Database:** `travel.dbo.*` with portal framework integration

## User Roles and Authorization

### Manager Role
- **Access Level:** Full management access
- **Permissions:** Can approve or decline travel requests, broader permissions than other roles
- **Code Pattern:** `blnManager = dicAuthorizedRoles.Exists("MANAGER")`

### Business Role  
- **Access Level:** Business operations management
- **Permissions:** Can view and manage business-related travel requests, approve/decline accounts for financial/administrative purposes
- **Code Pattern:** `blnBusiness = dicAuthorizedRoles.Exists("BUSINESS") or blnManager`

### Academic Role
- **Access Level:** Academic activities approval
- **Permissions:** Can approve or decline travel requests related to academic activities, receives notifications for academic approvals
- **Code Pattern:** `blnAcademic = dicAuthorizedRoles.Exists("ACADEMIC") or blnManager`

### Accountant Role
- **Access Level:** Financial approvals
- **Permissions:** Responsible for financial approvals, can approve/decline accounts associated with travel requests, receives notifications for account-related approvals
- **Code Pattern:** `blnAccounting = dicAuthorizedRoles.Exists("ACCOUNTANT")`

### Viewer Role
- **Access Level:** Read-only access
- **Permissions:** Has read-only access to travel requests, cannot approve or modify requests
- **Code Pattern:** `blnViewer = dicAuthorizedRoles.Exists("VIEWER")`

## File Structure

### Main Application Files
- **index.asp** - Main dashboard for searching and viewing travel requests
- **reports.asp** - Travel reporting functionality  
- **summary.asp** - Travel request summary and details
- **approvals.asp** - Approval workflow management
- **pending.asp** - Pending requests management

### Core Include Files
- **libHeader.asp** - Application-specific includes, authorization setup, database connections
- **libPortal.asp** - Core business logic and application functions  
- **libFooter.asp** - Application cleanup
- **libNotices.asp** - Notice and messaging system

### AJAX Handlers
- **ajax.asp** - Main AJAX request handler
- **ajax-multipart.asp** - Multipart form handling
- **xotheradvance.asp** - Other advance processing
- **xsources.asp** - Source data handling
- **xtip.asp** - Tips and help content
- **xtraveler.asp** - Traveler information processing

### Modular Components (/mods/)
- **personal.asp** - Personal information management
- **absence.asp** - Absence tracking integration
- **invoice.asp** - Invoice processing
- **destinations.asp** - Travel destination management
- **accounts_portal.asp** - Portal account integration
- **accounts_tem.asp** - TEM (Travel Expense Management) integration
- **accounts_pcard.asp** - P-Card account management
- **reimburse.asp** - Reimbursement processing
- **courses.asp** - Course-related travel
- **notes.asp** - Notes and comments
- **emails.asp** - Email notification system

### Request Management (/request/)
- **index.asp** - Travel request creation interface
- **save.asp** - Request saving logic
- **view.asp** - Request viewing interface
- **set.asp** - Request configuration

## Key Features

### Travel Request Management
- Create and submit travel requests
- Multi-stage approval workflow
- Status tracking (Pending, Approved, Declined, Completed, etc.)
- Proxy user support for delegation

### Approval Workflow
- Role-based approval stages (Academic, Business, Accounting)
- Automated notifications
- Status progression tracking
- Manager override capabilities

### Financial Integration
- Account management (Portal, TEM, P-Card)
- Reimbursement processing  
- Invoice handling
- Cost center integration

### Reporting and Analytics
- Travel request reports
- Status summaries
- Financial reporting
- Export capabilities

## Database Integration

### Core Tables
- `travel.dbo.countries` - Country reference data
- `travel.dbo.absences` - Absence type configurations
- `travel.dbo.trans_types` - Transportation types
- Portal framework tables for user management and authorization

### Session Variables
- Standard portal framework session variables
- Travel-specific request tracking
- Proxy user management

## Business Logic

### Authorization Flow
1. User authentication via portal framework
2. Role assignment based on Framework.AuthzRoles
3. Department-based data filtering
4. Proxy delegation support

### Request Lifecycle
1. **Initiated** - User creates travel request
2. **Submitted** - Request submitted for approval
3. **Pending** - Awaiting appropriate approver action
4. **Academic/Business/Accounting Approval** - Role-based approval stages
5. **Approved/Declined** - Final status
6. **Completed** - Post-travel completion

### Employee Classification Integration
- Faculty identification via EDW job details (`JOB_DETL_EMPEE_CLS_CD LIKE 'A%'`)
- Academic Professional identification (`JOB_DETL_EMPEE_CLS_CD LIKE 'B%'`)
- Active employment status validation

## Security Features

### Input Validation
- Standard portal framework validation functions
- SQL injection prevention
- Cross-site scripting protection

### Access Control
- Role-based page access restrictions
- Department-based data filtering  
- Proxy user validation
- Session management

## Integration Points

### External Systems
- **Portal Framework** - Authentication, authorization, user management
- **EDW (Enterprise Data Warehouse)** - Employee data and job classifications
- **TEM (Travel Expense Management)** - Financial account integration
- **P-Card System** - Purchasing card management

### Notification System
- Email notifications for approvals
- Status change notifications
- Reminder system integration

## Technical Notes

### Performance Considerations
- Database connection management
- AJAX-based updates for improved user experience
- Modular architecture for maintainability

### Browser Compatibility  
- CSS and JavaScript for modern browser support
- Select2 integration for enhanced dropdowns
- Font Awesome icons

### Deployment
- Classic ASP server requirements
- SQL Server database backend
- Portal framework dependencies
