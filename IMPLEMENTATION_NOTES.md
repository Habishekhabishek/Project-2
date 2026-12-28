# BTI Portal – Implementation Update

## Changes included

1. **In-app notifications**
   - Added a notification bell with unread count, a notification panel, mark-as-read and mark-all-as-read actions.
   - Notifications are derived from the current cash request, transfer, settlement, clearance and voucher records.
   - Role-based items are shown for Reporting Manager, Department Head, Accounts, Employee, HR/Admin, Super User and Management.

2. **Excel Total Expense validation**
   - Bill Settlement and Expense Voucher use the same Excel summary reader.
   - It looks for a `Total Expense` column or total cell, and recognizes `Grand Total`, `Net Total`, `Total Amount` and `Total` rows.
   - If a clear total row is not present, it sums the detected expense amount column.
   - The detected value is compared with the Final Approved Amount in Bill Settlement.

3. **Reports sidebar**
   - Added expandable report navigation: Overview, Employee, Cash Request, Voucher, Settlement and EL Booking reports.
   - Added report previews and Excel export, including a consolidated workbook.

4. **Main dashboard data**
   - Dashboard cards now read Employee Master, Cash Request, Cash Transfer and Expense Voucher data from the app's current browser storage.
   - Attendance and Leave cards show `Not configured` until those modules have actual data sources. Those two modules are placeholders in the uploaded project.

## Important current architecture limitation

This project currently stores its records in browser `localStorage`; it does not have a shared server database or real user authentication. The notification centre is therefore an **in-app, same-browser prototype** based on the selected demo role. It does not send email, push alerts, or synchronize notifications to another employee's device. A production multi-user notification workflow requires a shared backend/database and authenticated user accounts.

## Run locally on Windows

Open this project folder in VS Code, then in PowerShell:

```powershell
npm.cmd install
npm.cmd run dev
```

If dependencies are already installed, run only:

```powershell
npm.cmd run dev
```

To check the production bundle:

```powershell
npm.cmd run build
```

The archive intentionally excludes `node_modules`; npm will recreate dependencies from `package-lock.json`.
