# s3-object-browser User Manual

> **Note:** Replace the screenshot placeholders below with your own images when publishing to GitHub Wiki.

---

## Introduction

**s3-object-browser** is a lightweight, professional macOS client for S3‑compatible storage and Azure Blob Storage. It is designed to be fast, simple, and powerful—no heavy setup, no clutter.  

Key highlights:
- **Multi‑cloud ready:** AWS S3, S3‑compatible endpoints (Wasabi, MinIO, on‑prem), and Azure Blob (SAS).  
- **Professional features:** data migration between vendors, transfer tracking, and per‑request usage metrics.  
- **Easy to use:** clean layout, drag‑and‑drop uploads, fast search, and modern macOS UI.  

If you need a reliable, no‑nonsense storage browser that still includes advanced features like migration and metrics, **s3‑mac‑browser** is built for you.

---

## Table of Contents

1. Getting Started  
2. Connecting to Storage  
3. Browsing & Navigation  
4. Uploading & Downloading  
5. Managing Objects  
6. Object Properties & Activity  
7. Versions & Deleted Objects  
8. Metrics  
9. Data Migration Wizard  
10. Upload Parameters  
11. Language  
12. Troubleshooting  

---

## 1. Getting Started

Install and launch the app. The left sidebar is used to configure and save connection profiles.

**Screenshot placeholder:**  
<img width="320" height="771" alt="image" src="https://github.com/user-attachments/assets/45a135ee-bbe1-4a47-9884-139df3078a2e" />

---

## 2. Connecting to Storage

### AWS S3 / S3‑Compatible
1. Enter **Endpoint URL** (e.g., `s3.amazonaws.com` or your custom endpoint e.g. (local S3 endpoint) http://192.168.xx.xx).  
2. Enter **Region**, **Access Key**, and **Secret Key**.  
3. Click **Connect**.  

### Azure Blob (SAS)
1. Paste a **SAS URL** into the Endpoint field.  
2. Click **Connect**.  

**Screenshot placeholder:**  
`[Insert screenshot: connection settings]`

---

## 3. Browsing & Navigation

- Buckets/containers appear in the main list after connecting.  
- Double‑click a bucket/container or folder to enter it.  
- Use the breadcrumb bar to navigate back.  
- Use the search bar to filter items in the current view.  
- Use the new pagination arrows to navigate large folders (>1000 objects).  

**Screenshot placeholder:**  
<img width="1597" height="980" alt="image" src="https://github.com/user-attachments/assets/1769359d-4ae5-4210-9590-95e5aea19d1d" />

---

## 4. Uploading & Downloading

### Upload
- Drag and drop files into the main list area.  
- The transfer status window appears automatically during uploads.  
<img width="1144" height="430" alt="image" src="https://github.com/user-attachments/assets/5559244f-4e03-40da-a9dd-08daf053f903" />

### Download
- Right‑click any object → **Download**.  
- For folders or buckets, download will pull all objects under that prefix.  

---

## 5. Managing Objects

Right‑click on objects for actions:
- Download  
- Delete  
- Share link (S3 presigned / Azure SAS)  
- Copy actions (where supported)  

**Screenshot placeholder:**  
<img width="838" height="287" alt="image" src="https://github.com/user-attachments/assets/28275bd1-31ec-4e63-8b20-b122f0b513ff" />

---

## 6. Object Properties & Activity

The right panel has tabs:
- **Property**: metadata details  
- **Activity**: request/response logs  

**Screenshot placeholder:**  
<img width="461" height="610" alt="image" src="https://github.com/user-attachments/assets/8a77b065-b7f5-4b49-8831-f93bcfcef432" />


---

## 7. Versions & Deleted Objects

Use the eye‑icon toggle to show versions & delete markers.  
Older versions appear indented and dimmed.  

**Screenshot placeholder:**  
<img width="959" height="474" alt="image" src="https://github.com/user-attachments/assets/daf3d454-d2c9-4765-989f-c80379ea7426" />

---

## 8. Metrics

Metrics summarize requests and bandwidth over the last 72 hours.  
Per‑profile metrics ensure usage is kept separate by account.

**Screenshot placeholder:**  
<img width="222" height="84" alt="image" src="https://github.com/user-attachments/assets/4e25d13f-a6c3-451b-a2b2-6253b6dd8c27" />

<img width="511" height="365" alt="image" src="https://github.com/user-attachments/assets/72062c86-fa02-4fe8-b7b8-066cdbcb7f85" />

---

## 9. Data Migration Wizard

Use **Data Migration** to copy objects between:
- AWS S3  
- S3‑compatible endpoints  
- Azure Blob  

Steps:
1. Choose source profile + bucket/container  
2. Choose target profile + bucket/container  
3. Review flow diagram  
4. Create and run migration job  

**Screenshot placeholder:**  
<img width="226" height="81" alt="image" src="https://github.com/user-attachments/assets/8192ba86-17ae-4001-9f46-7bb19e4ebfe3" />
<img width="568" height="1138" alt="image" src="https://github.com/user-attachments/assets/9e386bf4-ae17-4ffe-a84a-6f2d3eb19419" />

---

## 10. Upload Parameters

Under **Edit → Upload Parameters**, you can tune:
- Multipart threshold  
- Multipart chunk size  
- Max concurrent requests  
- Max bandwidth  

These settings are saved globally
---

## 11. Language

Use **Edit → Language** to switch UI language.  
The app will switch immediately and persist the selection.

**Screenshot placeholder:**  
`[Insert screenshot: language menu]`

---

## 12. Troubleshooting

**Cannot connect**
- Check credentials and endpoint URL  
- For Azure SAS, ensure token has read/list permissions  

**Missing objects**
- Use the pagination arrows for large directories  

**Slow transfer**
- Adjust upload parameters  

---

## Contact

For help or feedback:  
**yangqi.kou@gmail.com**
