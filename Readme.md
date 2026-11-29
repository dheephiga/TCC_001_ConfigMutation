# TCC_001_ConfigMutation

Demo UiPath Studio project for **Issue #1** of *Try, Catch, Conquer*:  
**[The 50-Invoice Mistake (And the `In` Argument That Changed Anyway)](YOUR_SUBSTACK_ISSUE_1_LINK_HERE)**

This project shows how modifying a `Dictionary` passed as an **`In`** argument inside a child workflow quietly mutates `Main.xaml` and how to prevent it in standard XAML.

---

## What's Inside

* **`Main.xaml`** — Loops through three vendors (`Domestic`, `International`, `Domestic`), passes `Config` as an `In` argument, and logs `Config("TaxCode")` after the loop.
* **`processInvoice_Broken.xaml`** — Uses `Dictionary(Of String, Object)` for `in_Config` and overwrites `in_Config("TaxCode") = "EXPORT"` inside an `If` block, accidentally mutating `Main.xaml` for all subsequent invoices.
* **`processInvoice_Fixed.xaml`** — Locks `in_Config` as `IReadOnlyDictionary(Of String, Object)` and uses a local `taxCode` variable for the international vendor override.

---

## How to Run

### 1. See the Bug
1. Open `project.json` in **UiPath Studio** (Windows / VB).
2. Open `Main.xaml` and make sure **Invoke Workflow File** points to `processInvoice_Broken.xaml`.
3. Hit **Run** and check the Output Panel:

```text
Posted Domestic invoice with TaxCode: DOMESTIC
Posted International invoice with TaxCode: EXPORT
Posted Domestic invoice with TaxCode: EXPORT
After Loop - Main.xaml Config TaxCode is now: EXPORT

```

### 2. See the Fix

* **Fix 1 (Read-Only + Local Variable):** Point **Invoke Workflow File** in `Main.xaml` to `processInvoice_Fixed.xaml` and hit **Run**.
* **Fix 2 (Clone on Invoke):** Keep `processInvoice_Broken.xaml`, open **Import Arguments**, and pass `New Dictionary(Of String, Object)(Config)` into `in_Config`.

Expected Output after either fix:

```text
Posted Domestic invoice with TaxCode: DOMESTIC
Posted International invoice with TaxCode: EXPORT
Posted Domestic invoice with TaxCode: DOMESTIC
After Loop - Main.xaml Config TaxCode is now: DOMESTIC

```

---

## Requirements

* UiPath Studio (Windows compatibility, VB)
* No external packages or Orchestrator setup required.
