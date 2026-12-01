---
title: "System Config Export and Import"
date: "2026-12-01T00:00:00.000Z"
mimeType: "text/x-markdown"
---

The **System Config Export** and **System Config Import** pages move system configuration from one {{% system-name %}} system to another. A common use is building and testing configuration in a development or QA system, then moving the finished work into production without re-entering it by hand.

Export writes the selected items to a single file. Import reads that file, compares every item against the target system, and shows what is **New**, **Modified**, or **Unchanged** before anything is written. You choose which items to apply, and the system reports what succeeded and what failed.

{{% info %}}
These pages replace the older System Configuration tool, which is still available as **Control Panel > System > System Configuration (Legacy)** and is described in [Import/Export JSON Files](./import-export-json-files.md). Import a file with the same tool that created it.
{{% /info %}}

## Before You Begin

- **SuperUser access is required.** Both pages show "This page requires super user access." until SuperUser access is unlocked for your session. See [Super User Quick View Portlet](../../e-chart/super-user-quick-view-portlet.md) for how to unlock it.
- **Some modules also check their own permissions** on the system you import into:
  - **Layout** requires the **Manage Layouts** permission. Layouts marked as system layouts also require **Manage System Layouts**.
  - **System Settings** requires the **System Settings** permission.
  - **Employer Portal** portlets require the **Save Widgets** permission.
- **Test in a non-production system first.** Import into a copy or test system, confirm the result, and only then import into production.
- **There is no undo.** Each module is applied independently. If one module fails, items already applied from other modules stay in place. The results window tells you exactly what was applied and what failed.

## What You Can Export

Choose any of these modules on the export page. Some modules bring related items along automatically, so the file is complete on its own.

- **Abbreviations**
- **Autocomplete Fields**
- **Document Types**
- **Flowsheets**, including every observation the flowsheet uses, plus those observations' list values and reference ranges.
- **Layout** (custom layouts saved in the database).
- **Employer Portal**, including the employer organization's portal settings, its portal portlets, and any custom layouts those portlets use. Built-in layouts are not included because every system already has them.
- **System Reports**
- **System Settings**
- **Libraries**
- **Departments**
- **Partitions**

## Exporting Configuration

1. On the system that has the configuration you want to copy, go to **Control Panel > System > System Config Export**.
2. In **Modified Since**, clear the date to list every item, or enter a date to list only items changed after that date. See [The Modified Since Filter](#the-modified-since-filter) below.
3. Click the **...** button next to **Modules** and check each module you want. The list has a filter box plus **Select All** and **Un-Select All** links.
4. Click **Search**. A grid appears on the right for each module you picked.
5. Check the rows you want to export. You can pick rows from several grids at once; they all go into the same file.
   - Use the grid's search, filter, and sort controls to find items quickly.
   - In the left column, each grid has its own row. Its checkbox selects or clears every row in that grid, and its arrow button scrolls to that grid.

   ![The System Config Export page with two modules searched and rows selected](./system-config-export-and-import.assets/export-page.png)

6. Click **Download All Selected**. A progress window shows each module as it is gathered.
7. When gathering finishes, a small **Download** window offers **Download JSON** and **Download YAML**. Click either one to save the file. Both files contain the same configuration; JSON is the usual choice, and YAML is easier to read and edit by hand.

   ![The Download window with Download JSON and Download YAML links](./system-config-export-and-import.assets/export-download-window.png)

8. Save the file somewhere you can reach from the target system, such as a shared drive or the work ticket.

{{% note %}}
If you click **Download All Selected** without selecting any rows, the page shows "Nothing selected" and no file is created.
{{% /note %}}

### The Modified Since Filter

**Modified Since** is filled in with today's date when the page opens. If you leave today's date in place and click **Search**, modules that use the filter list only items changed after the start of today, which usually means an empty grid. Clear the date, or choose an earlier date, before searching.

The date filters these modules: **Layout**, **Document Types**, **Employer Portal**, **System Reports**, and **System Settings**. All other modules ignore the date and always list every item.

### What Is Not Exported

- **Secret system settings.** Passwords, keys, and other secret or protected settings are exported as `********` instead of their real value. On import they cannot be selected, so you must set them by hand on the target system.
- **Record ID numbers.** Internal IDs differ from system to system, so they are left out. The target system matches each item by its name or code instead (see [How Items Are Matched](#how-items-are-matched)).

The file also records where it came from: the source system's address, the user who exported it, the system version, and the export time. This information is not imported.

## Importing Configuration

1. On the system that should receive the configuration, go to **Control Panel > System > System Config Import**.
2. Click **Choose File** next to **Select Configuration File to Import** and pick the JSON or YAML file. A message confirms how many items the file contains.
3. Wait while the page analyzes the file. A progress panel shows each module as it is checked. During this step the system looks up every item in the file on this system; nothing is written yet.
4. If the file contains observations or an employer organization that can't be matched automatically, a window asks you to choose. See [Resolving Observations](#resolving-observations) and [Choosing an Employer Organization](#choosing-an-employer-organization).
5. Review the results. The **Modules** list on the left shows each module with its count of new and modified items. Click a module to see its items on the right. The first module that has differences opens automatically.

   ![The import review showing one modified and one new abbreviation](./system-config-export-and-import.assets/import-review.png)

6. For any **Modified** item, click **View Changes** to see each differing field side by side, with the **Current** value on this system and the **Incoming** value from the file. Long text such as layout HTML and report SQL is shown as a line-by-line comparison.

   ![The Differences window comparing the current and incoming value of a field](./system-config-export-and-import.assets/import-differences.png)

7. Check the items you want to import and clear the ones you don't. New and modified items start out checked. Use **Select All** and **Select None** to change every item in the module you are viewing.
8. Repeat the review for each module in the **Modules** list.
9. Click **Import Selected** at the top of the page. A progress panel shows each module as it is written.
10. Read the **Import Results** window. It lists each module with the number of items applied or failed.

    ![The Import Results window showing one abbreviation applied](./system-config-export-and-import.assets/import-results.png)

11. Test the imported configuration right away.

{{% tip %}}
To confirm an import, choose the same file again. Everything you imported should now show as **Unchanged**.
{{% /tip %}}

### Item Statuses

- **New**: the item does not exist on this system. Importing it adds it.
- **Modified**: a matching item exists but at least one compared field is different. Importing it updates the existing item; it does not create a duplicate. Click **View Changes** to see the differences.
- **Unchanged**: a matching item exists and every compared field is the same. There is nothing to import, so it can't be selected.

**Show only differences** is checked by default, which hides Unchanged items. Clear it to see every item in the file.

### Items You Can't Select

Some new or modified items have a disabled checkbox and a note after their name. These items are never written:

- **(secret value not exported; set it manually)**: a secret system setting. Enter the value on this system yourself.
- **(EO not found)**: a portal setting or portlet for an employer organization that doesn't exist on this system. Create the employer organization first, then import the file again.

### Resolving Observations

Flowsheets carry their observations with them. Each observation is matched by its LOINC code, then by its concept ID. An observation with neither is matched by its name:

- If no observation on this system has that name, a new observation is created.
- If exactly one has that name, the flowsheet uses it. The existing observation is not changed.
- If more than one has that name, the page can't tell which one is meant.

After analyzing the whole file, the page lists every observation with more than one name match in a single **Resolve Observations** window. For each one, choose **Use:** followed by the existing observation you want (each choice shows its LOINC code and units, if any, and its observation code), or choose **Create new observation**. Click **Apply choices** when you are done. Any observation you leave on **— Select —**, or every observation if you close the window, is created as a new observation.

### Choosing an Employer Organization

An employer organization's portal configuration is attached to the employer organization with the same name on this system. Only charts with the **Employer Organization** chart type are considered.

- If one employer organization matches, it is used automatically.
- If more than one matches, a **Choose Employer Organization** window lists them with their name, ID, and date of birth. Click **Use this** next to the right one, or click **None of these**.
- If none match, or you choose **None of these**, the portal settings and portlets for that employer organization show **(EO not found)** and can't be imported.

The employer organization's own chart is never created or changed by an import; it is only used to find where the portal configuration belongs.

## How Items Are Matched

The import decides whether an item is New or Modified by looking for an existing item with the same name or code. Only the compared fields decide whether an existing item shows as Modified, but when an item is imported, every exported setting for that item is written.

- **Abbreviations**: matched by the abbreviation. Compares the abbreviation, plural abbreviation, term, and plural term.
- **Autocomplete Fields**: matched by module, field, and value. A value is either New or Unchanged; usage counts are not copied.
- **Document Types**: matched by the document type code. Compares the code and description.
- **Flowsheets**: a flowsheet is matched by its name, and each item on it by its description and observation. A new flowsheet is given the next available flowsheet number on this system.
- **Observation Codes**: matched by LOINC code, then concept ID, then name (see [Resolving Observations](#resolving-observations)).
- **Observation List Values**: matched by value within the matched observation.
- **Observation Ranges**: matched by criteria within the matched observation. Compares the range and units.
- **Layout**: matched by module and layout name. Compares the layout HTML, system layout flag, help text, active flag, and document type.
- **Employer Portal**: matched by employer organization name (see [Choosing an Employer Organization](#choosing-an-employer-organization)).
- **Portal Settings**: matched by setting name for the matched employer organization. Compares the value.
- **Portal Portlets**: matched by module and portlet for the matched employer organization. Compares position and whether the portlet is collapsed.
- **System Reports**: matched by report name. Compares the description, category, notes, SQL, restricted, active, and real-time flags. Run counts and last-run dates are not copied.
- **System Settings**: matched by module, section, and item. Compares the value.
- **Libraries**: matched by library name. A library is either New or Unchanged.
- **Departments**: matched by department name. Compares the description and status.
- **Partitions**: matched by partition code. Compares the name, description, options, identifier, type, active, required, order, and restricted settings. The medical record number counter is not copied.

{{% warning %}}
Importing portal portlets replaces the whole set of portlets for that portal module. After the import, the module on this system has exactly the portlets in the file, and any portlets that exist only on this system are removed from that module.
{{% /warning %}}

The import applies modules in the right order automatically. For example, observations are written before the flowsheets that use them, and new observations are linked to their flowsheet items.

## Troubleshooting

- **"This page requires super user access."**: unlock SuperUser access for your session, then reload the page.
- **The export grids are empty**: check **Modified Since**. Clear it to list every item.
- **"Failed to analyze the configuration file"**: the system could not look up items in one module, usually because your security role can't read that kind of record. Nothing was written. Fix the permission, or remove that module from the file, and choose the file again.
- **A module is listed as "not supported by System Config import; skipped."**: the file contains a type of configuration this tool does not import. The rest of the file is still analyzed normally.
- **"unresolved reference, not written"** in the results: the item depends on something that wasn't imported, such as a flowsheet item whose observation was cleared. Select the related item too, and import the file again.
- **A module shows FAILED in the results**: check that you have that module's permissions (see [Before You Begin](#before-you-begin)). For **Layout**, if any layout in the batch fails, none of the selected layouts are saved.
