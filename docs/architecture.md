# Radara: proposed AWS architecture

Radara runs on AWS so models can be deployed to clinics that work offline, images and results sync securely when a connection returns, and every screening result is traceable for clinical validation and programme audit.

## Request flow

1. Clinic X-ray
2. IoT Greengrass
3. On-site screening
4. Priority testing
5. HealthImaging
6. DynamoDB
7. QuickSight
8. SageMaker AI review

## Services

### AWS IoT Greengrass

**Role:** Run models offline at clinics

Deploys and updates the screening model on clinic laptops and edge devices, running it with no internet and syncing results later.

### AWS HealthImaging

**Role:** Store medical images

Stores chest X-ray images in DICOM form with encryption and access controls suited to health data, for review and validation.

### Amazon SageMaker AI

**Role:** Train and evaluate models

Trains and evaluates screening models on curated, consented datasets, tracking every version and its validation results before deployment.

### Amazon S3

**Role:** Keep datasets and audit records

Holds de-identified training data, model artefacts and audit exports with encryption, versioning and strict access policies.

### Amazon DynamoDB

**Role:** Record screenings and referrals

Stores screening scores, referrals, test results and clinician decisions with a complete audit history per site.

### Amazon QuickSight

**Role:** Programme dashboards

Shows screening volumes, flag rates and testing follow-through by site and campaign, with row-level access for each programme.

## Principles

- **Health data stays protected**. Images and results are encrypted, access is role-based and every view is logged.
- **Every model version is traceable**. Each result records the model version and settings used, for validation and audit.
- **Built for low connectivity**. Clinics keep screening offline and sync when a signal is available.

## Safeguards

- **A screening aid, not a diagnosis**. Radara flags X-rays for priority testing. Confirmatory tests and clinicians decide diagnosis and treatment.
- **Validation before clinical use**. Clinical validation and NAFDAC and other regulatory review are required before Radara is used in patient care.
- **Uncertainty shown**. Low-quality or uncertain images are routed to a clinician and never reported as clear.
- **Patient privacy**. Health data is encrypted, access is role-based, and training data is consented and de-identified.

## MVP scope

Before any clinical use, we run a validation study with a TB programme and a teaching hospital. Radara scores X-rays alongside the usual reading, and results are compared with radiologist reads and confirmatory tests, to support regulatory review.

- Offline screening on clinic devices
- Image quality checks
- Priority testing list
- Comparison with radiologist reads and test results
- Programme dashboard
