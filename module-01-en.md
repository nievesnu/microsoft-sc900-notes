# Introduction to security, compliance and identity concepts

## Layers of security

Examples of security layers include:

* **Physical security**: limiting access to a datacenter to authorised staff only.
* **Identity and access security controls**: such as **multi-factor authentication (MFA)** or **condition-based access**, to control access to infrastructure and change control.
* **Network perimeter security**: includes protection against DDoS attacks.
* **Network security**: segmentation and access controls to limit communication between resources.
* **Compute layer security**: securing access to on-premises or cloud machines by closing ports.
* **Application layer security**: making sure applications are free of vulnerabilities.
* **Data layer security**: controlling access to, and encrypting, business and customer data.

---

## CIA model: **Confidentiality, Integrity, Availability**

---

## **Zero Trust** model

**It assumes every network is open and untrusted.**
**Key principle**: *"Trust no one, verify everything."*

### Guiding principles:

1. **Verify explicitly**: authenticate and authorise based on identity, location, device, data, etc.
2. **Least privileged access**: JIT, JEA, adaptive policies and data protection.
3. **Assume breach**: segmentation, encryption, analytics and defensive actions against threats.


## The six foundational pillars of Zero Trust:

1. **Identities**: users, services or devices must authenticate and follow the principle of least privilege.
2. **Devices**: monitor their health and compliance.
3. **Applications**: detect Shadow IT, control permissions and access.
4. **Data**: must be classified, labelled and encrypted.
5. **Infrastructure**: assess configuration, JIT access, telemetry, automatic blocking.
6. **Networks**: segmentation, micro-segmentation, end-to-end encryption, real-time monitoring and analytics.

---

## Encryption and hashing

### **Encryption**

The process of making data unreadable without the secret key.
**Types:**

* **Symmetric**: the same key encrypts and decrypts.
* **Asymmetric**: a key pair (public and private).

### **Encryption of data at rest**

Data physically stored.
**Example**: if an attacker gets hold of an encrypted disk without the key, **they won't be able to read the data.**

### **Encryption of data in transit**

Data on the move (over the Internet or private networks).
**Example**: using **HTTPS**.
**It protects against outside observers**.

### **Encryption of data in use**

Protecting data in volatile memory (**RAM, CPU**).
**Example**: protected enclaves in the CPU.

### **Hashing**

* **Hash**: a unique fixed-length value.
* **It is not encryption**: it can't be reversed.
* **Common use**: storing passwords.

**Salting**: adding a random value to the text before hashing it → makes dictionary attacks harder.

---

## **Governance, Risk and Compliance (GRC)** concepts

### **Governance**

The set of rules and processes used to direct and control an organisation.
**Example**: access policies, administrative privileges, etc.

![Governance](https://github.com/user-attachments/assets/f2c55c42-022e-475d-a7f7-63adf627efe4)

### **Risk**

Assessing and responding to threats (internal or external).

* **External**: weather, pandemics, cyberattacks.
* **Internal**: leaks, fraud, unauthorised access.

### **Compliance**

Following national and international laws and regulations.

**Compliance is not the same as security**, but security is part of compliance.

#### Key compliance concepts:

* **Data residency**: the physical place where data is stored.
* **Data sovereignty**: data is subject to the laws of the place where it is collected or stored.
* **Data privacy**: transparency in how personal data is collected, used and shared.


> Every organisation must **understand and correctly apply compliance concepts**, because they are required to **meet minimum legal standards.**


### Assessment result:

![Result](https://github.com/user-attachments/assets/31735f6d-0278-4e99-bf3b-715bda27e541)
