# SAP S/4HANA Stock Transport Order (`UB`) End-to-End Case Study: Plant-to-Plant Transfer & Master Data Troubleshooting

![SAP S/4HANA MM](https://img.shields.io/badge/SAP-S%2F4HANA%20MM-0070B8?style=flat-square&logo=sap)
![Process](https://img.shields.io/badge/PROCESS-STO%20(UB)%20%7C%201010%20%E2%86%92%201020-2E7D32?style=flat-square)
![Troubleshooting](https://img.shields.io/badge/TROUBLESHOOTING-DE%20SHORT%20TEXT%20FIX-EF6C00?style=flat-square)

## 1. Executive Summary & Business Scenario

This portfolio project documents an end-to-end **Intra-Company Stock Transport Order (STO – Document Type `UB`)** executed on **SAP S/4HANA** between **Supplying Plant `1010` (Hamburg)** and **Receiving Plant `1020` (Berlin)** within **Company Code `1010`**.

In addition to executing the complete plant-to-plant transfer workflow (**Master Data Plant Check `MM03`**, **STO Creation `ME21N`/`ME23N`**, **Goods Receipt `MIGO 101`**, and **Multi-Plant Stock Reconciliation `MMBE`**), this case study demonstrates root-cause troubleshooting of a language-key master data error (`No short text maintained in language DE`) resolved via `MM02`.

---

## 2. End-to-End Process Architecture & T-Code Map

| Phase | Process Step | SAP T-Code / Movement | Key Configuration & Operational Output |
| :--- | :--- | :--- | :--- |
| **1. Master Data** | Plant Extension Verification | `MM03` | Confirmed Material `640` is maintained in both **Plant `1010` (Hamburg)** and **Plant `1020` (Berlin)**. |
| **2. Exception** | STO Creation Error Analysis | `ME21N` | Initial `UB` STO creation blocked by missing German description: **`No short text maintained in language DE`**. |
| **3. Resolution** | Language Description Fix | `MM02` | Maintained `DE` short text (`ST37 KALTGEZOGENER STAHL`) alongside `EN` text for Material `640`. |
| **4. Ordering** | Stock Transport Order (`UB`) | `ME23N` | Created **STO `4500000195`** (`Item Category U`, **30 PC** from `1010 Hamburg` to `1020 Berlin`). |
| **5. Logistics** | Goods Receipt (Receiving Plant) | `MIGO` (`101`) | Executed Goods Receipt against **STO `4500000195`** into **Plant `1020` / SLoc `0001`** (`Document is O.K.`). |
| **6. Audit** | Multi-Plant Stock Overview | `MMBE` | Verified final stock split: **`100 PC`** at `1010 Hamburg` (`30 PC` Consignment) and **`30 PC`** at `1020 Berlin`. |

---

## 3. Key Master Data & Document Trace

| Object / Document | Value / ID | Description |
| :--- | :--- | :--- |
| **Company Code** | `1010` | Intra-company transfer (no external vendor billing) |
| **Supplying Plant** | `1010` | Hamburg |
| **Receiving Plant** | `1020` | Berlin (`Storage Location 0001`) |
| **Material** | `640` | `EN`: ST37 SOGUK CESME CELIK MIL (20mm) / `DE`: ST37 KALTGEZOGENER STAHL |
| **STO Document** | `4500000195` | Document Type `UB`, Item Category `U`, Quantity **`30 PC`**, Date `10.12.2026` |
| **Final Stock Split** | `130 PC` total | `100 PC` (`1010 Hamburg`) + `30 PC` (`1020 Berlin`) |

---

## 4. Step-by-Step Execution & System Proof

### 1. Multi-Plant Material Master Verification (`MM03`)
Verified that Material **`640`** is extended and active in both **Plant `1010` (Hamburg)** and **Plant `1020` (Berlin)** prior to initiating the stock transfer.

![MM03 Plant Extension 1010 and 1020](01_MM03_Plant_Extension_1010_1020.jpg)

### 2. Root-Cause Error During STO Creation (`ME21N`)
Attempting to create the **`UB` Stock Transport Order** from `1010 Hamburg` triggered a blocking error on Item 10: **`No short text maintained in language DE`**.

![ME21N DE Short Text Error](02_ME21N_Error_DE_Short_Text.jpg)

### 3. Master Data Resolution (`MM02`)
Maintained the missing **German (`DE`)** material description (**`ST37 KALTGEZOGENER STAHL`**) in the additional data descriptions view of Material **`640`**, alongside the existing English (`EN`) description.

![MM02 DE Description Fix](03_MM02_DE_Description_Fix.jpg)

### 4. Stock Transport Order Creation (`ME23N`)
Successfully created **STO `4500000195`** (`Document Type UB`, **Item Category `U`**) transferring **30 PC** of Material **`640`** from **Supplying Plant `1010` (Hamburg)** to **Receiving Plant `1020` (Berlin)** with committed delivery on `10.12.2026`.

![ME23N STO 4500000195](04_ME23N_STO_4500000195.jpg)

### 5. Goods Receipt at Receiving Plant (`MIGO 101`)
Executed **Goods Receipt (`Movement Type 101`, GR stock in transit)** against **STO `4500000195`** for **30 PC** into **Plant `1020` (Berlin) / Storage Location `0001`** (`Document is O.K.`).

![MIGO Goods Receipt 101 Berlin 1020](05_MIGO_GR_101_Berlin_1020.jpg)

### 6. Multi-Plant Stock Overview Reconciliation (`MMBE`)
Verified final inventory balances across **Company Code `1010`** (**130,000 PC** total Unrestricted-Use):
* **Plant `1010` (Hamburg):** **`100,000 PC`** Unrestricted-Use (`0001`) + **`30,000 PC`** Vendor Consignment
* **Plant `1020` (Berlin):** **`30,000 PC`** Unrestricted-Use (`0001`)

![MMBE Stock Overview 1010 and 1020](06_MMBE_Stock_Overview_1010_1020.jpg)
