
==How do debit card payments work? When a customer swipes their debit card at a POS terminal or uses it at an ATM, how does the system verify the PIN, check the account balance, and process the transaction in real-time? How do you design a system that integrates with multiple banks’ core banking systems while handling millions of transactions with sub-second latency?==

**Concepts**: ==Debit Card Authorization, PIN Verification, Real-Time Balance Checking, Bank Core System Integration, Transaction Limits, ATM/POS Processing, Card Activation, Transaction Reversal, Bank Settlement==


![](https://miro.medium.com/v2/resize:fit:875/1*fgfkHghDvpwEpulsKeBB6Q.png)

· [A Real-World Problem](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#4ee7)  
· [Part 1: Requirements & Core Challenges](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#ce09)  
· [Part 2: Scale & Capacity Planning](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#46c5)  
· [Part 3: High-Level Architecture](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#704e)  
· [Part 4: Debit Card Transaction Flow](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#8b69)  
· [Part 5: PIN Verification & Security](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#dc32)  
· [Part 6: Real-Time Balance Checking](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#fa62)  
· [Part 7: Bank Integration Architecture](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#0dfd)  
· [Part 8: Transaction Limits](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#f153)  
· [Part 9: Database Design](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#ff16)  
· [Part 10: API Design](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#cdc7)  
· [Part 11: Transaction Reversal](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#b880)  
· [Part 12: Failure Handling](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#d2c2)  
· [Part 13: Scaling Strategies](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#3e68)  
· [Part 14: Monitoring & Observability](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#ce55)  
· [Part 15: Cost Analysis](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#8181)  
· [Part 16: Trade-offs & Future Improvements](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#4ea6)  
· [Summary](https://codefarm0.medium.com/designing-a-debit-card-processing-system-pin-authentication-bank-integration-real-time-balance-5c07a4f76ffd#ba4f)

## A Real-World Problem

**Aadvik (Interviewer):** “Sara, imagine you’re building a debit card processing system. Customers can use their debit cards at POS terminals, ATMs, and online. The system needs to verify PINs, check account balances in real-time, enforce transaction limits, and integrate with multiple banks’ core banking systems. How do you design this system?”

**Sara (Candidate):** _[Thoughtful pause]_ “This is a complex real-time payment processing challenge with direct bank integration. Debit card processing involves several key components:

1. **PIN Verification**: Verify cardholder’s PIN securely
2. **Real-Time Balance Checks**: Check account balance before transaction
3. **Bank Integration**: Integrate with multiple banks’ core banking systems
4. **Transaction Limits**: Enforce daily and per-transaction limits
5. **ATM/POS Support**: Handle both ATM and POS transactions
6. **Card Management**: Card activation, PIN management, card blocking
7. **Transaction Reversal**: Handle failed transactions and reversals
8. **Settlement**: Daily settlement with banks”

**Aadvik:** “Exactly. And here’s what makes it interesting: Debit card processing handles billions of transactions globally. A typical debit card network processes 50,000+ transactions per second during peak times. How do you handle this scale while maintaining real-time balance checks and sub-second latency?”

**Sara:** “The scale is significant, and real-time processing is critical. We need a highly available, distributed architecture that can handle high transaction volumes while maintaining low latency for balance checks and PIN verification. Let me start with some clarifying questions to understand the requirements better.”

**Aadvik:** “Great! Ask away.”

**Sara:** “I have several questions:

**Scale and Usage:**

1. What’s the expected transaction volume? Peak TPS?
2. How many banks are we integrating with?
3. How many cardholders are we supporting?
4. What’s the average transaction amount?

**Functional Requirements:**  
5. Do we support both ATM and POS transactions?  
6. Do we support online debit card payments?  
7. What transaction limits do we need to enforce?  
8. Do we need to support card activation and PIN management?

**Bank Integration:**  
9. What protocols do banks use? (ISO 8583, REST APIs, SOAP?)  
10. Do all banks use the same protocol or different?  
11. What’s the expected latency for bank API calls?  
12. How do we handle bank downtime?

**Non-Functional Requirements:**  
13. What’s the acceptable latency for authorization?  
14. What’s the availability target?  
15. What security standards do we need to comply with?”

**Aadvik:** “Excellent questions! Let me give you the requirements:”

## Part 1: Requirements & Core Challenges

### A. Functional Requirements

1. **Transaction Types:**

- ATM transactions (cash withdrawal, balance inquiry, PIN change)
- POS transactions (merchant payments, cashback)
- Online debit card payments (with PIN/OTP)

**2. Card Operations:**

- Card activation and deactivation
- PIN verification and validation
- PIN change and reset
- Card blocking and unblocking
- Card replacement

**3. Transaction Processing:**

- Real-time authorization (PIN verification + balance check)
- Transaction reversal (for failed transactions)
- Balance inquiry
- Transaction history

**4. Transaction Limits:**

- Daily transaction limit (e.g., ₹50,000/day)
- Per-transaction limit (e.g., ₹25,000/transaction)
- Daily withdrawal limit (e.g., ₹20,000/day)
- Monthly transaction limit

**5. Bank Integration:**

- Integration with multiple banks’ core banking systems
- Support for different bank protocols (ISO 8583, REST, SOAP)
- Real-time balance checking
- Transaction posting to bank accounts

**6. Security & Compliance:**

- PCI-DSS compliance for card data
- PIN encryption (never store plaintext PIN)
- Secure PIN transmission
- Audit logging

### B. Non-Functional Requirements

1. **Scale:**

- 500 million transactions per month
- Average: 190 TPS
- Peak: 10,000+ TPS (during peak hours)
- 50 million cardholders
- 100+ bank integrations

**2. Latency:**

- Authorization response: < 1 second (p95)
- Balance inquiry: < 500ms (p95)
- PIN verification: < 200ms (p95)

**3. Availability:**

- 99.99% uptime (allows ~4 minutes downtime/month)
- Zero data loss
- Automatic failover

**4. Security:**

- PCI-DSS Level 1 compliance
- PIN encryption (AES-256)
- End-to-end encryption
- Secure key management

**5. Compliance:**

- PCI-DSS requirements
- RBI guidelines (for India)
- Regional compliance requirements
- Audit logging

### C. Core Challenges

1. **Real-Time Balance Checks**: Check account balance in real-time before transaction
2. **Bank Integration Complexity**: Different banks use different protocols and systems
3. **PIN Security**: Never store plaintext PIN, secure PIN transmission
4. **High Volume**: Handle 10,000+ TPS with sub-second latency
5. **Transaction Limits**: Enforce multiple limit types (daily, per-transaction, withdrawal)
6. **Bank Downtime**: Handle bank API failures gracefully
7. **Transaction Reversal**: Handle failed transactions and reversals
8. **Settlement**: Daily settlement with multiple banks

**Aadvik:** “Also, let’s start by understanding the scale. Debit card processing handles massive volumes. How do you handle this?”

**Sara:** “The scale is significant. Let me break down the numbers:”

## Part 2: Scale & Capacity Planning

### A. Transaction Volume

**Monthly Volume:**

- 500 million transactions per month
- Average: 190 TPS
- Peak: 10,000+ TPS (during peak hours: 9 AM — 11 AM, 6 PM — 9 PM)

**Transaction Distribution:**

- ATM transactions: 60% (300M/month)
- POS transactions: 35% (175M/month)
- Online transactions: 5% (25M/month)

**Peak Load Scenarios:**

- Black Friday: 15,000+ TPS
- Salary day: 12,000+ TPS
- Festival season: 10,000+ TPS

### B. Data Storage

**Transaction Data:**

- 500M transactions/month × 1KB per transaction = 500GB/month
- Annual: 6TB/year
- Retention: 7 years = 42TB

**Card Data:**

- 50M cardholders × 2KB per card = 100GB
- PIN data: Encrypted, minimal storage

**Total Storage:**

- Transaction data: 42TB (7 years)
- Card data: 100GB
- Indexes and metadata: ~10TB
- **Total: ~52TB**

### C. Network Bandwidth

**Peak TPS: 10,000**

- Request size: 2KB
- Response size: 1KB
- Total: 3KB per transaction

**Peak Bandwidth:**

- 10,000 TPS × 3KB = 30MB/s = 240Mbps
- With overhead: ~300Mbps

**Average Bandwidth:**

- 190 TPS × 3KB = 570KB/s = 4.5Mbps

## Part 3: High-Level Architecture

**Sara:** “Let me design the high-level architecture for debit card processing. I’ll start with a functional view, then show the detailed architecture.”

### A. High-Level Functional Architecture

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*CnoC8fWfNBixLO_M)

mermaid code — [link](https://mermaid.live/edit#pako:eNqFVV1v2jAU_SuRnzotZYSUQqOpEh_bVGlQNNAeluzBJIZYS2zkOHQt4r_v2g7UgTAsRbbPuffc6xt_7FDME4ICtBZ4kzqLYcQcaEW5NMAoo4TJIoxQNYrQb2Oi2mAxCeFzFkTklOGssLjZ8zyEr5F7ZhllJDSd8w1L8oJfK56wxAxOMpkTsaUx0alwQY7zekKlTCsiVGMu6BuWlLOD-eel-PS4EJgVONb4THAQKShbWzIjLJKfRNAVjbX3QVLhjk3UZGdPU-ej853mVBYnYjWBCWZ4TXKoZs19AAlttarrKKlRitmaWEI_yJaIAmcHMXsZB66m-BXTjCSOZVdcKfITkwRGyhTqPMTsjw3VSq3IQYI3kohQG1YTUwrBJY955gyWhRQm9pXQYywxxFSdM5dcQIlq8cbD8EaRS1yQD7XyxikJb3Rn41-2euPqDgQFwfmVDNQqimrZxdlaPbNK7wTuGLhzAk8NPG0Oqc7M7e2jvV0NoQ5MI1EdlUau0nyHtdmFPdxsbP3MZoPxsBk3VbbzuBC3ygl-0nWzs2zeXf5rdnJAaok3cefJW5LHEN5lqnOZmiIX7lSaoGAFdx9xUQ73IFZztFNeEZIp3AERCmCYkBUuMxmhiO3Bb4PZL85zFEhRgqfg5To96pSbBO7LMcWwafMjKmCHETHiJZMoeNASKNihvyjo37Xa0O78fvvhzuv2PBe9osC_v2_1_G7Xb3t-u9Pvtf29i9500Har3-u6iCQUTuHEvA76kdj_A7AD9lA)

**Core Functional Components:**

1. **Authorization Service**: Main transaction processing, coordinates all operations
2. **Card Verification Service**: PIN verification + transaction limit enforcement (merged)
3. **Card Management Service**: Card lifecycle management (activation, PIN change, blocking)
4. **Transaction Reversal Service**: Handles failed transactions and reversals
5. **Bank Adapter**: Abstracts bank protocol differences

### B. Detailed System Architecture (Scaled)

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/0*jbA8aivNIxDY9624)

mermaid code-[link](https://mermaid.live/edit#pako:eNqNVW1v2jAQ_iuWP3Va2hFSCoumSrx0GxoF1qB9WLIP18SA1cRGjtOOVv3vc5yEmjTAIoXYd8_z-Ljz2S845BHBLl4J2KzRYhAwpJ40uy8Mw5gSJv0AFwM0gS0RAf5TwPKnv7j11YsWRCSUQZwavvnM89Xb6JuxmDLiFx80h22S638DSZ5gW-IIi4pBLaoSpcLqz8fVrCm2-biCGsAv9-LT9YRDhAYQAwuJOLGcR8QjDUmq1iuHTWtlcl16_XzMBX0GSTmr6AZ2CCL6RQRd0lBDKl5uR6aj4uqQ5-Mp-ogmNKEyrYntCdwCgxXR6Xy_9B15JCKFuGIsBLAUQr1Y5avRDqVlzCRRo5yqMjMA9mCaGlKUQ_oRbCQRvoaXE_RVQEKeuHgw947gkoc8_g4sihWhmqPSkOqcjL0Z6nV6joXubryFhbxZf34i7BFIUPHmn4YYjXyMBv6ZmZ7RoCgDT-VKEO_n5EOtCjlBV-Ao8o5ENPXP9EfRwjUxvT9g-QC-_tUaN4-6jlIQSE78sTylaVUJb5tKkqTv8m8Xmbe1-JALoq2UrWq4doFrn8JNC9z0EK4WbH5SnJ9fG51Z2PNTosleHg9NrlJwZy1Ab13Y6DeaZU_ljbaDNTRoM9jY1qbmAQ1N0cV_g_2HmmHWsFp7lFncN-707OPu9nH39Fim9vqlGaI3c-GqnT6HFJpgWgVb6qKiEXaX6jIhFk7UxQL5HL_kzADLtTr4AuyqYUSWkMUywAF7VbwNsN-cJ9iVIlNMwbPVeqeTbSK1SUYUVCclO6tQm5eIIc-YxK7taA3svuC_2O1dXrTUc-n0Wp8v7U7XtvAWu87V1UXX6XSclu202r1uy3m18LNetXXR63YsrOouubgt7lx99b7-A8xSYjQ)

### C. Core Services

**1. Authorization Service**

- Main transaction processing service
- Coordinates card verification, balance check, bank debit
- Handles transaction authorization end-to-end
- Checks balance via bank adapter (no separate service)
- Manages transaction state

**2. Card Verification Service**

- **Card Status Check**: First validates card status (ACTIVE, BLOCKED, EXPIRED) — rejects blocked/expired cards before any further processing
- **PIN Verification**: Verifies cardholder PIN, encrypts/decrypts PIN, caches PIN validation results
- **Transaction Limits**: Enforces daily, per-transaction, withdrawal limits, tracks limit usage, updates limits in real-time
- Combined service for efficiency (PIN and limits checked together)

**3. Card Management Service**

- Card activation, deactivation
- PIN change, reset
- Card blocking, unblocking

**4. Transaction Reversal Service**

- Handles failed transactions
- Reverses transactions
- Handles dispute resolution

**5. Bank Adapter Framework**

- Abstracts bank protocol differences
- Handles ISO 8583, REST, SOAP protocols
- Circuit breaker for bank failures
- Connection pooling

## Part 4: Debit Card Transaction Flow

### A. ATM Transaction Flow

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/0*MRgZsSYsQ7UI9LQ2)

[mermaid code -](https://mermaid.live/edit#pako:eNqtVt1O2zAUfhXLV0ML9A9oiaZKpe1QxV8FjE0TEjLJgVokTrAdoFS92d3eYy-x1-FJZsdJ67RpQWi9SGP7O5-Pz3fOcSbYi3zALhbwkADzoEfJHSfhFUPqFxMuqUdjwiTqJkJGIfDllc7FMSIi_bsAHlJGgmXQAZHwRMYaOCTjEOZTJYSJHJ0Df6QepMRqGHH6QiSNGMoWShwk3L8ETm-plyItBr2E7LXVLPuE3Xd8Ekvg2lIPUTYuB2vUQIiEsrt0bFDmmcdss91W0XHRgAngxlP0GfWZ3mQ4ODFghVC4LCjuwqnPtDxCfrnhlfbEU_bXLAlvgDtIicbHyj3_OqbMQSSMEiYdJDlhgnja-FqOY5iaTfTMo9qiGHzzzKa0s3MBXDTkkQdCoIs54wKXBbf5rGnFuUIe1-gyToNijqcioqJzREMqxaLbK1iycJcvrtu8OwLv3ghyLolMROrCp073YnDZRxW0f3TaPez31Fv_x3Bw1u9t2CckQSbmfhB59-CjiKP-c0w5-AawzqvFONtElSUWO5h2mliqoB54AWVgwngGRETsLdpc8zxDy-gsJ9IUzbN6HTcEwoiFOlo6eDsc7bZVeq4ui2LFZhUwJ7LgmfEsl2Y1leM2S-lJQP3KgD3q_3LedalT4qFIAvmek76RjrYIpgw-mE0GCP6snNDpYaYPy07sw_tqq6ykCxHdJwFR94fqcQ8J5WO1ZQ9uqCzqVqbZAciZcW7U8TzdxuZGM7SJ0ALewq1wy0Wvv_7Wqk61WnWyPc4TT_e1tFhO4KmA3NHAZZcXg2wL1YljHj1mxbeCqxi-AtW32Nca5AfrEm8Ephd951TCphzxKLkbbbxJlGa1olI3SHoVoNfff3Laxd51ntwqsSkwWUSsazjFeyk_9fs6yjJ6saP0qIiBpb1DjKxWom7OJV91t83Suv_sAfgf7Zf_qx3a6K-EBrNmmBfbUskt3ZzWWuYLdvAdpz52b4kKhIPVTiHRYzzRJldYjiCEK-yqVx9uiW5B-IpNlZ36RvkZRSF2JU-UZZpAM54kTbjsc282y5WvwLs6cbC7l1Jgd4KfsVvbaWy1dvdqe83tVr2-W681HTzG7m59q1Fr1Kq7261Gs7FT3546-CXdtLrVau44GHwqI35svjLTj83pP0GhgHc)

### B. POS Transaction Flow

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/0*fPvjfhBmbO3lP8BJ)

[mermaid code](https://mermaid.live/edit#pako:eNqtVutO2zAUfhXLv0Bk0Au0JZoqldJNaFwqWqFpqoRMckotEjtzHKBU_bO32uvsSXacS2uSttuk8SPYznc-n_OdS7OgnvSBujSG7wkID845e1QsnAiCfxFTmns8YkKTfhJrGYKqvhnejAiL039jUCEXLKiCrkB5M1xU33xmGl7YPKVg8xDWR1VsL9GzEahn7oHBm61U_I1pLgXJX1Stzph46vks0qCMldmSfL8ZbFAXcZxw8Zjut4dToIu9Bc-ehWwful0UyCWjFx4B6TPlkwMyEMal4cV1hkUAwvLg3VJ0tyZBsf74oI66Cw_t70USPoByCKZNzTEY_z7iwiEslInQDglzl-65v8z4maf5M7K_1zd75kd4v6WxS4ZKehDHZKyYiI29FCUuC27zWcfIaeK9A8Wn3EujWfGnh_NMjz0UAkW55CHX8X4u32bDXZT9GXhPGeNIM53EqWR7vf744m5AjsjZ5U3_y-AcV4Ovw4vbwfm-7TcLdGZ7FkjvCXwiFRm8RlyBnwF2eVVWzyY6qrDYEtl5t7Qm5-AFXICfxnALLJbiT7RFJouK20S3Rmc1V1TpLm4I4rxweyb38O9yZJgVn_A3lYrVrC52U8BwKOU5PUD_H7gup8sOsBdFSj5vU7nEnrIVjbW2sDC5RQEtZEIFPNNk721K4F8_ftadWq1WAm12YpR4ps82O1HW8e8D3j5Oqna76qaKLtdNMbrzQKZJsMauV9cSJwYSqeI2xx6kOB1B6wBSohmLIhAxCZiZkXvjg_p-1ddu9719H6uVr6dzkSfbPC3j3T3xL435v_qu0O8T40GlQ7KnD9uHrvUu94M69FFxn7pThhE7FG8JmdnThTGZUD1DoSfUxaUPU5YEekInYol2-Av3TcqQulolaKlk8jhb8SSRjxfknwmrU4W-guobsalbb6Yc1F3QV9ydNA87rdP6afu402i0GvW2Q-fUbTUOm_VmvdY67jTbzZPG8dKhb-mttcNO-8ShJpNSXWWfJ-lXyvI3LS7cmg)

### C. Key Differences: ATM vs POS

**ATM Transactions:**

- Immediate cash withdrawal
- Customer’s bank debits account immediately
- No merchant involved
- Settlement: Direct bank-to-bank

**POS Transactions:**

- Merchant payment
- Customer’s bank debits account immediately
- Merchant’s bank credits account later (T+1 settlement)
- Merchant involved

## Part 5: PIN Verification & Security

**Aadvik:** “PIN security is critical. How do you handle PIN verification securely?”

**Sara:** “PIN security is non-negotiable. We never store plaintext PINs and use encryption at every step.”

### A. PIN Security Architecture

**PIN Storage:**

- **Never store plaintext PIN**
- Store PIN hash (one-way hash, cannot be reversed)
- Use secure hashing algorithm (bcrypt, PBKDF2)

**PIN Transmission:**

- Encrypt PIN before transmission (AES-256)
- Use TLS 1.3 for all communication
- PIN encrypted end-to-end

**PIN Verification Flow:**

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*2Znst2RFOw-bLJcJ)

mermaid code — [link](https://mermaid.live/edit#pako:eNqVVG1r2zAQ_itCn1Lw0saN8yKGYctgDaylbGEfRqBc7UssasueJGfzQv77JNlNHMeFzR-E7_Tcc3fPSdrTKI-RMqrwZ4kiwk8cthKytSDmK0BqHvEChCYrlBkXkF7ufAaNv6AioMgjVBmeXJfYx-XDN5Q7HqGDLx_Id5R8wyPQPBek2buM-wji5UMMhUZpA61JGrsfbFFLpUouts6uUfX62sq7MGwKZWQlQSiIXBVfrRZKv3-W1-E-Ahk_iTJ7RukRo5CsTNL4qeDiULPZoJ2hOW-6XhuXSXRqnNUtV677JlWH6QRuk528Hb5FgtELWUCUoKt5YJl3kPK4VlWiKlN91eaCVNcB5I432Tsp2uK4OVk-MtjIPCORjWz4MFXYUN1zpXq5wrA1P3Y59v8T3H4tvoa9Les57ghY5Jk5Jk5ecgcq6cB6y7RdXy-FU7M_fWcYPc1Z9d_Q5WyMTsQaTgar1RdGAmIOaqlRXf37jM6rRRG35x7jm4estdWQUo9uJY8p24AZskczc2_A2nRvQ9ZUJ5jhmjLzG-MGbJt0LQ4mztzDH3meUaZlaSJlXm6TI09ZmIP5-tIcvdKUinKRl0JT5s8cB2V7-puy0Xw8vJ0Ek5vRxB_702B269GKsmA6HPn-ZDIORoE_nY_nB4_-cVlvhrNp4FGMuc7lff3CuYfu8BeiUprm)

### B. PIN Encryption

**Encryption at Terminal:**

- PIN encrypted using terminal’s encryption key
- Encrypted PIN sent to gateway
- Terminal never sends plaintext PIN

**Encryption at Gateway:**

- Gateway receives encrypted PIN
- Re-encrypts PIN for bank transmission
- Uses bank-specific encryption key

**PIN Hashing (Storage):**

- Bank stores PIN hash (not plaintext)
- PIN verification: Compare hash of entered PIN with stored hash
- One-way hash (cannot reverse)

### C. PIN Verification Caching

**Why Cache?**

- Reduce bank API calls
- Improve latency
- Reduce bank load

**Cache Strategy:**

- Cache PIN validation results
- TTL: 5 minutes (short, for security)
- Cache key: `card_number + transaction_timestamp`
- Invalidate on PIN change

**Cache Implementation:**

- Redis for distributed caching
- Encrypted cache keys
- Automatic expiration

## Part 6: Real-Time Balance Checking

**Aadvik:** “How do you check account balance in real-time before every transaction?”

**Sara:** “Real-time balance checking is critical for debit cards. We check balance directly from the bank during transaction authorization. We use a write-through cache pattern to ensure balance accuracy.”

### A. Balance Check Flow

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*OFHMHCBWWy6pnX8_)

mermaid code — [link](https://mermaid.live/edit#pako:eNqFVEtu2zAQvQrBVYvKrgxb0QeFAdcB2iziRdOgQGGgoKWxRUQiFYpymhjedNED9Da9Tk7SESnJip2kWggeet6bN_NG3NFYJkAjWsJtBSKGc842iuVLQfApmNI85gUTmswqnV6B2vIYCCtNKBV_YJpLQZo_TlFzFqcm_wskvLThadZHJm5mCSs0qDq3DkkTP59cZ12UZcXFxsQ2y757QgfTqakYkU_QaEkwP2PY6IeVej_dsTiWldA_RJWvQO37PCxr5X_m2h7VjzkaIHOvTnTEHZHHX39HruO67gG4kBqI3GKLT5DXJZDYolcWTdZSGXVccM1ZRrYs44kdtBTZvaWEDIFW3yUvy__WWcijMg2NSF4eXs-XqO2NXIjbiqt78o6cw4prdBY3p9RG8Zu5zFdcYBFZgDKS31riHlVDbE1pWVu2mTXkAOqy5ynENyf5OGjvMGcDeEF4zxTy-PtPhzTCLdlVFcfQzrKv-Njur4qJksXGkllRKBx3YngWcPekXk_bK9t5XaC90PVmTu08vymuYaBTJatNemBshvqs1U5DanejMtQJueM6NZSousKd6nZNyRyD9hPqy3utafS5yEADdehG8YRGa4b76NAcVM7qmO5qwiXVKeSwpBH-TGDNqkwv6VLsEYcf83cpcxppVSHSdNjxWNnNZdSdKtxWUPN6QWg09gwHjXb0J0bj8dA7C4LRxA3CkRf4Dr2nkRcOvYnvuuOzSTj2J_7eoQ-mpjsM_EmIjx96Izd03cCheENpqS7tfWiuxf0_CfyyaA)

### B. Balance Caching Strategy: Write-Through Pattern

**Why Cache Balance?**

- Reduce bank API calls for balance inquiries (not for transactions)
- Improve latency for balance inquiry API calls
- Reduce bank load

**Write-Through Cache Pattern:**

- **No TTL-based caching for transactions** — Always get balance from bank during transaction
- **Cache updated immediately after transaction** — Write-through pattern ensures cache always reflects bank balance
- **Cache used only for balance inquiry API** — Not used for transaction authorization

**Cache Update Flow:**

1. Transaction authorization: Always check balance from bank  
2. Bank debits account and returns new balance  
3. Immediately update cache with new balance (write-through)  
4. Next balance inquiry uses cached balance (if recent)  
5. Next transaction: Always check from bank again

**Cache Key:**

- `balance:{account_number}`
- Per-account caching
- Distributed cache (Redis)

### C. Balance Consistency Guarantee

**Critical Rule:**

- **Never use cached balance for transaction authorization**
- Always get balance from bank during transaction
- Cache is updated via write-through after transaction completes

**Why This Approach?**

- Prevents stale balance issues
- Ensures accuracy for every transaction
- Cache is only for balance inquiry API (non-critical read)

**Balance Inquiry API (Separate from Transaction):**

- Can use cached balance (if available)
- Cache updated via write-through from transactions
- If cache miss, fetch from bank

## Part 7: Bank Integration Architecture

**Aadvik:** “How do you integrate with multiple banks that use different protocols?”

**Sara:** “Bank integration is complex. Different banks use different protocols. We use an adapter pattern to abstract protocol differences.”

### A. Bank Adapter Framework

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*m2DkUwTBMzEnwUBzkUFGkQ.png)

### B. Bank Adapter Interface

**Common Operations:**

- `verifyPIN(cardNumber, encryptedPIN) → boolean`
- `checkBalance(accountNumber) → Balance`
- `debitAccount(accountNumber, amount) → TransactionResult`
- `creditAccount(accountNumber, amount) → TransactionResult`
- `reverseTransaction(transactionId) → ReversalResult`

### C. Protocol Handlers

**1. ISO 8583 Handler**

- Financial messaging standard
- Used by many banks
- Binary protocol
- Message types: 0100 (authorization), 0200 (financial), 0420 (reversal)

**2. REST API Handler**

- Modern banks use REST APIs
- JSON/XML format
- HTTP/HTTPS
- Easier integration

**3. SOAP Handler**

- Legacy banks use SOAP
- XML format
- WSDL-based
- More complex

### D. Circuit Breaker Pattern

**Why Circuit Breaker?**

- Banks can be unavailable
- Prevent cascading failures
- Fail fast when bank is down

**Circuit Breaker States:**

- **Closed**: Normal operation
- **Open**: Bank unavailable, fail fast
- **Half-Open**: Testing if bank recovered

**Implementation:**

- Open circuit after 5 consecutive failures
- Half-open after 30 seconds
- Close circuit after successful request

### E. Connection Pooling

**Why Connection Pooling?**

- Bank connections are expensive
- Reuse connections
- Reduce latency

**Pool Configuration:**

- Pool size: 10–50 connections per bank
- Keep-alive: 60 seconds
- Timeout: 5 seconds

## Part 8: Transaction Limits

**Aadvik:** “How do you enforce transaction limits?”

**Sara:** “Transaction limits are enforced at multiple levels: daily limits, per-transaction limits, withdrawal limits.”

### A. Limit Types

**1. Daily Transaction Limit:**

- Maximum amount per day (e.g., ₹50,000/day)
- Resets at midnight
- Tracks total transactions per day

**2. Per-Transaction Limit:**

- Maximum amount per transaction (e.g., ₹25,000/transaction)
- Applied to each transaction
- Prevents large fraudulent transactions

**3. Daily Withdrawal Limit:**

- Maximum ATM withdrawal per day (e.g., ₹20,000/day)
- Separate from transaction limit
- Tracks ATM withdrawals

**4. Monthly Transaction Limit:**

- Maximum amount per month (e.g., ₹500,000/month)
- Resets at month start
- Tracks monthly transactions

### B. Limit Enforcement Flow

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*o6Lr98zsCtUZ5pt-)

[mermaid code](https://mermaid.live/edit#pako:eNqtVdGOEjEU_ZWmrw7jwDALNIZEIFETd7PiqokhMWXmwjTOTLHt4LKEFxPf_AT9EH-HL7HTjmyzBJbV5WFCb3vOPee2vV3jmCeACZbwpYQihhGjc0HzSYH0b0GFYjFb0EKh56VK34JYshgQlWbIBbuhivEC1RP7qCEVyXsQbMZis9JhqKaQO3eMJU4NZgwJk3a4v2o0qJaMqKJTKut5-3W0N_r9A5qIFbMywp5NxdP--vLVBXqCXrOcKbmxVDRWbEkVHHLmpj2w5AQJOvH9FLoIBL0AbZyybIXeSToHqzvWqE9FmU9BeCjRajeuLJr9rehLpmzIptKhxjFxTh6Ctt9-h4EXBIFlgExCzXrOpHRpDzkYDQh6U4JYucS3wNHgn8WcVDkrdi81FMl_7uEwhfhzfWqIZbng-sTwJQh0ENX0ay0GaCxFxpLZ0mEpBBTKcWrC4-rWShtuRbvwFVc0sxQmiPq3dGj768ejGLwE0bgStJDVldC31-o-2W_Lv8tw18W-ObT9-f1RtH9gKk0E_Uqzh8oO_X2wEXhsU2z9Ww-qvzbhtC3itktIdl2p9jMGWWbKpU3gvk6FPTwXLMFkRvXd9XAOIqfVGK8riglWKeQwwUT_TWBGqwR4Umw0Trfbj5znmChRaqTg5Tzd8ZSLquPU78guqk9vAmLIy0JhEvYMByZrfK1HYehHZ91usx10e82o2_HwCpOo50ftThCEZ-1e2Gl3Nh6-MTkDv9uJPKxfAsXFuX29zCO2-QNxQlCV)

### C. Limit Tracking

**Daily Limit Tracking:**

- Track total transactions per day
- Update in real-time
- Cache for fast access
- Reset at midnight

**Limit Storage:**

- Database: Persistent storage
- Redis: Real-time tracking
- Update both on transaction

**Limit Update:**

1. Transaction approved  
2. Update daily usage: current_usage + amount  
3. Update cache  
4. Update database (async)

## Part 9: Database Design

**Aadvik:** “What data do you need to store? How do you design the database schema?”

**Sara:** “We need to store card data, transactions, limits, and more. Here’s the schema:”

### A. Database Schema

**1. Cards Table:**

CREATE TABLE cards (  
    card_id VARCHAR(50) PRIMARY KEY,  
    card_number_hash VARCHAR(255) NOT NULL,  -- Hashed card number  
    account_number VARCHAR(50) NOT NULL,  
    bank_id VARCHAR(50) NOT NULL,  
    card_type VARCHAR(20) NOT NULL,  -- DEBIT, ATM, POS  
    pin_hash VARCHAR(255) NOT NULL,  -- Hashed PIN  
    status VARCHAR(20) NOT NULL,  -- ACTIVE, BLOCKED, EXPIRED  
    daily_limit DECIMAL(15, 2) NOT NULL,  
    per_transaction_limit DECIMAL(15, 2) NOT NULL,  
    daily_withdrawal_limit DECIMAL(15, 2) NOT NULL,  
    issued_at TIMESTAMP NOT NULL,  
    expires_at TIMESTAMP NOT NULL,  
    created_at TIMESTAMP NOT NULL,  
    updated_at TIMESTAMP NOT NULL,  
    INDEX idx_account_number (account_number),  
    INDEX idx_bank_id (bank_id),  
    INDEX idx_status (status)  
);

**2. Transactions Table:**

CREATE TABLE transactions (  
    transaction_id VARCHAR(50) PRIMARY KEY,  
    card_id VARCHAR(50) NOT NULL,  
    account_number VARCHAR(50) NOT NULL,  
    bank_id VARCHAR(50) NOT NULL,  
    transaction_type VARCHAR(20) NOT NULL,  -- ATM, POS, ONLINE  
    amount DECIMAL(15, 2) NOT NULL,  
    currency VARCHAR(3) NOT NULL DEFAULT 'INR',  
    status VARCHAR(20) NOT NULL,  -- PENDING, APPROVED, DECLINED, REVERSED  
    decline_reason VARCHAR(255),  
    terminal_id VARCHAR(50),  
    merchant_id VARCHAR(50),  
    authorization_code VARCHAR(50),  
    balance_before DECIMAL(15, 2),  
    balance_after DECIMAL(15, 2),  
    created_at TIMESTAMP NOT NULL,  
    completed_at TIMESTAMP,  
    FOREIGN KEY (card_id) REFERENCES cards(card_id),  
    INDEX idx_card_id (card_id),  
    INDEX idx_account_number (account_number),  
    INDEX idx_status (status),  
    INDEX idx_created_at (created_at)  
) PARTITION BY RANGE (created_at);

**3. Daily Limits Table:**

CREATE TABLE daily_limits (  
    limit_id VARCHAR(50) PRIMARY KEY,  
    card_id VARCHAR(50) NOT NULL,  
    limit_date DATE NOT NULL,  
    daily_usage DECIMAL(15, 2) NOT NULL DEFAULT 0,  
    withdrawal_usage DECIMAL(15, 2) NOT NULL DEFAULT 0,  
    transaction_count INT NOT NULL DEFAULT 0,  
    created_at TIMESTAMP NOT NULL,  
    updated_at TIMESTAMP NOT NULL,  
    FOREIGN KEY (card_id) REFERENCES cards(card_id),  
    UNIQUE KEY uk_card_date (card_id, limit_date),  
    INDEX idx_limit_date (limit_date)  
);

**4. Transaction Reversals Table:**

CREATE TABLE transaction_reversals (  
    reversal_id VARCHAR(50) PRIMARY KEY,  
    original_transaction_id VARCHAR(50) NOT NULL,  
    reversal_type VARCHAR(20) NOT NULL,  -- FULL, PARTIAL  
    amount DECIMAL(15, 2) NOT NULL,  
    status VARCHAR(20) NOT NULL,  -- PENDING, COMPLETED, FAILED  
    reason VARCHAR(255),  
    created_at TIMESTAMP NOT NULL,  
    completed_at TIMESTAMP,  
    FOREIGN KEY (original_transaction_id) REFERENCES transactions(transaction_id),  
    INDEX idx_original_transaction (original_transaction_id),  
    INDEX idx_status (status)  
);

**5. Banks Table:**

CREATE TABLE banks (  
    bank_id VARCHAR(50) PRIMARY KEY,  
    bank_name VARCHAR(100) NOT NULL,  
    protocol_type VARCHAR(20) NOT NULL,  -- ISO8583, REST, SOAP  
    endpoint_url VARCHAR(255),  
    api_key VARCHAR(255),  
    status VARCHAR(20) NOT NULL,  -- ACTIVE, INACTIVE  
    created_at TIMESTAMP NOT NULL,  
    updated_at TIMESTAMP NOT NULL  
);

### B. Database Sharding

**Sharding Strategy:**

- Shard by `bank_id` (each bank's transactions in separate shard)
- Or shard by `card_id` (hash-based sharding)
- Enables horizontal scaling

**Partitioning:**

- Partition transactions table by date (monthly partitions)
- Archive old partitions
- Improves query performance

## Part 10: API Design

**Aadvik:** “What APIs do you expose? How do you design the API endpoints?”

**Sara:** “We expose APIs for authorization, balance inquiry, card management, and more. Here are the key endpoints:”

### A. Authorization APIs

1. **Authorize Transaction**

**Endpoint:** `POST /api/v1/transactions/authorize`

**Request:**

{  
  "card_number": "4111111111111111",  
  "encrypted_pin": "encrypted_pin_data",  
  "amount": 1000.00,  
  "currency": "INR",  
  "transaction_type": "POS",  
  "merchant_id": "merchant_123",  
  "terminal_id": "terminal_456"  
}

**Response (200 OK):**

{  
  "transaction_id": "txn_123456",  
  "status": "approved",  
  "authorization_code": "AUTH789",  
  "amount": 1000.00,  
  "balance_after": 9000.00,  
  "authorized_at": "2024-01-15T10:30:00Z"  
}

**2. Balance Inquiry**

**Endpoint:** `POST /api/v1/balance/inquiry`

**Request:**

{  
  "card_number": "4111111111111111",  
  "encrypted_pin": "encrypted_pin_data"  
}

**Response (200 OK):**

{  
  "account_number": "1234567890",  
  "balance": 10000.00,  
  "currency": "INR",  
  "available_balance": 10000.00,  
  "inquired_at": "2024-01-15T10:30:00Z"  
}

### B. Card Management APIs

**1. Activate Card**

**Endpoint:** `POST /api/v1/cards/activate`

**Request:**

{  
  "card_number": "4111111111111111",  
  "encrypted_pin": "encrypted_pin_data",  
  "activation_code": "ACT123"  
}

**Response (200 OK):**

{  
  "card_id": "card_123",  
  "status": "active",  
  "activated_at": "2024-01-15T10:30:00Z"  
}

**2. Change PIN**

**Endpoint:** `PUT /api/v1/cards/pin`

**Request:**

{  
  "card_number": "4111111111111111",  
  "old_encrypted_pin": "encrypted_old_pin",  
  "new_encrypted_pin": "encrypted_new_pin"  
}

**Response (200 OK):**

{  
  "card_id": "card_123",  
  "status": "pin_changed",  
  "changed_at": "2024-01-15T10:30:00Z"  
}

### C. Transaction APIs

**1. Get Transaction**

**Endpoint:** `GET /api/v1/transactions/{transaction_id}`

**Response (200 OK):**

{  
  "transaction_id": "txn_123456",  
  "card_id": "card_123",  
  "amount": 1000.00,  
  "currency": "INR",  
  "status": "approved",  
  "transaction_type": "POS",  
  "merchant_id": "merchant_123",  
  "authorization_code": "AUTH789",  
  "balance_before": 10000.00,  
  "balance_after": 9000.00,  
  "created_at": "2024-01-15T10:30:00Z",  
  "completed_at": "2024-01-15T10:30:01Z"  
}

**2. Reverse Transaction**

**Endpoint:** `POST /api/v1/transactions/{transaction_id}/reverse`

**Request:**

{  
  "reversal_type": "FULL",  
  "reason": "Transaction failed at merchant"  
}

**Response (200 OK):**

{  
  "reversal_id": "rev_789",  
  "original_transaction_id": "txn_123456",  
  "status": "completed",  
  "amount": 1000.00,  
  "reversed_at": "2024-01-15T10:35:00Z"  
}

## Part 11: Transaction Reversal

**Aadvik:** “How do you handle failed transactions and reversals?”

**Sara:** “Transaction reversal is critical. But we must be careful — not every failure means the debit actually went through. On a timeout or ambiguous response, we don’t know the true outcome. Triggering an immediate reversal could reverse a transaction that actually succeeded, effectively crediting the customer twice. So we first confirm the failure before reversing.”

### A. Reversal Scenarios

**1. Transaction Failure After Debit:**

- Bank debited account
- Transaction failed (network error, timeout)
- Must reverse debit

**2. Merchant Cancellation:**

- Transaction approved
- Merchant cancels order
- Must reverse transaction

**3. Dispute Resolution:**

- Customer disputes transaction
- Investigation finds in favor of customer
- Must reverse transaction

### B. Reversal Flow

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/0*FaxeoPu_dXnejsix)

[mermaid code](https://mermaid.live/edit#pako:eNqVVttu2zgQ_ZUBn1LAcWs7F1dYBPCtRVA0TZ22DwsDBS2NbMISqZKUkzTIaz-gn7hfsiNKsmVLdloDMkRyzpkzwxlST8xXATKPGfyRovRxLPhC83gmgX4J11b4IuHSwhTXqA2P7lCvhY_AzWYKirk6aMjlahDwxKLOANkQinGzcWZ1bUwq5MKN61bjYWYz5pbPuWlw-YGHK56ZuJd8Pf_fi-D06mo89OA9WvikxUJICuSL5tJw3wolc8x4eEp2e0ivagdjtFxEpuqJRxZGEXIN72gp1QgnLrgpmkTJAAO4F3ZZLr7KQdnvRlkERc6g5rJk8pUMhY4xaP0z16-vEq18JEKrQBeQnA4jgzCI52KRqtRshXwRMarUwmtyVojMZZmqkHquaoLuLGUdJg8ERWkFZW_I_ZUKQ6eLVi25HS3RX21pI6US4rb6Mc9AAxpOOqYFXXrO6Ombdrtd0dWsrVJmXu5yZ4dyLU7Wk93OfxfB8y5zhadg9eBziqS2TreLzHY8n6fEpL6PZs-gpD_dl7vDnCGR6qMZW0p7qSIHvk15FD0e42tuhq9JwKkCDySvDHBwezv99G0yrrMeqd-bbYGCdKLyAq5sCNxTKYBdapUulrvkrppL_1ktH8rR0fweAx5Lbtk8o7L3_iry20Mt2hjcnRVRBF_lSqp7-YcxFs12TUcLjWM6yiz-fZSuL_eUyUqoO4Mj8V6HYHJBxsWS5rEAD8mz2_OYP1AqrBZo4L9fvyGM-AJCVS5Kql4Qco2EX_DtYbwRcOg830nK5naaZlebsU393wIeq1Ta4hxo6v-cButXg9uJ0mqkMRCWOs_P6OCkRI1xLuyrCuCgyp1T4-WtKlCDhC6ANQYv33N_1trTybfJ9K5s7TqTu1SppNN5JMxyq2OyptZtBh3VP1JxElHRshZbaBEwL-TUDC0WUxnzbMyeMtYZs0uMccY8eg0w5GlkZ2wmnwlHt_6_SsXMszolpDs8Njypi7r4qNnMaqok1KNsq5jXuXQczHtiDzQ677X7F287by_P-t3uRTdbfWTeRbfd6_Q6by7O-r3L3nn37LnFfjqvb9r9y_MWy7Zf6Y_5x5T7pnr-H0ZyEDg)

### C. Reversal Timeout

**Reversal Timeout:**

- If reversal doesn’t complete within 30 seconds, retry
- Maximum 3 retries
- If all retries fail, flag for manual intervention

## Part 12: Failure Handling

**Aadvik:** “What happens when things go wrong?”

**Sara:** “We handle failures gracefully with retries, circuit breakers, and fallbacks.”

### A. Failure Scenarios

**1. Bank API Unavailable:**

**Problem**: Bank’s core banking system is down

**Mitigation**:

- Circuit breaker opens after 5 failures
- Queue transactions for retry
- Show user: “Service temporarily unavailable”

**Recovery**: When bank recovers, process queued transactions

**2. PIN Verification Timeout:**

**Problem**: PIN verification request times out

**Mitigation**:

- Retry PIN verification (max 2 retries)
- If still fails, decline transaction

**Recovery**: User can retry transaction

**3. Balance Check Timeout:**

**Problem**: Balance inquiry times out

**Mitigation**:

- Retry balance check (max 2 retries)
- If still fails, decline transaction (safety first)

**Recovery**: User can retry transaction

**4. Transaction Reversal Failure:**

**Problem**: Reversal request fails

**Mitigation**:

- Retry reversal (max 3 retries)
- If all retries fail, flag for manual intervention

**Recovery**: Manual reversal by operations team

**5. Network Failure:**

**Problem**: Network connection lost during transaction

**Mitigation**:

- Transaction in pending state
- Poll bank for transaction status
- Update transaction status when connection restored

**Recovery**: Transaction status updated automatically

### B. Idempotency

**Why Idempotency is Critical:**

- Network retries can cause duplicate requests
- User might retry transaction
- System must handle duplicate requests gracefully

**Implementation:**

- Each transaction request has unique `transaction_id`
- Check if transaction_id already exists
- If exists, return existing transaction status (don’t process again)
- If new, process transaction

## Part 13: Scaling Strategies

**Aadvik:** “How do you scale this system to handle 10,000+ TPS?”

**Sara:** “Scaling requires multiple strategies across different components:”

### A. Horizontal Scaling

**1. Authorization Service:**

- Stateless services → scale horizontally
- Load balancer distributes requests
- Auto-scale based on TPS and latency
- Each instance handles subset of transactions

**2. Card Verification Service:**

- Stateless PIN verification and limit checking
- Scale horizontally
- Cache PIN validation results and limit usage

### B. Database Scaling

**1. Read Replicas:**

- Read replicas for read-heavy workloads
- Separate read and write paths
- Reduces primary database load

**2. Sharding:**

- Shard transactions table by bank_id or card_id
- Each shard handles subset of transactions
- Enables horizontal scaling

**3. Partitioning:**

- Partition by date (monthly partitions)
- Archive old partitions
- Improves query performance

### C. Caching Strategy

**Multi-Layer Caching:**

**L1: Application Cache (In-Memory)**

- Cache PIN validation results (5 min TTL)
- Cache limit usage data
- LRU eviction, 100MB per instance

**L2: Redis Cache (Distributed)**

- PIN validation results (5 min TTL)
- Balance data (write-through, no TTL for transactions)
- Daily limit usage (24 hour TTL)
- Transaction status (1 hour TTL)

**L3: Database (Persistent)**

- Source of truth
- Used for writes and cache misses

### D. Bank Integration Scaling

**1. Connection Pooling:**

- Maintain connection pools per bank
- Pool size: 10–50 connections
- Reuse connections

**2. Circuit Breaker:**

- Prevent cascading failures
- Fail fast when bank is down
- Automatic recovery

**3. Load Balancing:**

- Multiple bank adapter instances
- Distribute load across instances
- Health checks

## Part 14: Monitoring & Observability

**Aadvik:** “How do you monitor this system?”

**Sara:** “Comprehensive monitoring is essential for a payment system.”

### A. Key Metrics

**1. Transaction Metrics:**

- Transaction success rate
- Transaction latency (p50, p95, p99)
- Transactions per second (TPS)
- Failed transactions count
- PIN verification success rate

**2. Business Metrics:**

- Total transaction volume (daily, monthly)
- Total transaction value (daily, monthly)
- Active cardholders
- Average transaction amount
- Transaction type distribution (ATM, POS, Online)

**3. System Metrics:**

- API response time
- Database query latency
- Redis cache hit rate
- Bank API latency
- Error rates

**4. Financial Metrics:**

- Settlement amounts
- Reversal rate
- Dispute rate

### B. Alerting Rules

**Critical Alerts:**

- Transaction success rate < 99%
- Transaction latency p95 > 1 second
- Bank API failure rate > 1%
- Database connection pool > 90%
- Error rate > 0.1%

**Warning Alerts:**

- Transaction latency p95 > 500ms
- Cache hit rate < 80%
- Bank API latency > 500ms
- Queue depth > 1000

### C. SLOs & SLIs

**Service Level Indicators:**

- Transaction success rate: 99.9%
- Transaction latency: p95 < 1 second
- API availability: 99.99%
- Bank API uptime: 99.9%

**Service Level Objectives:**

- 99.9% of transactions complete successfully
- 95% of transactions complete within 1 second
- 99.99% API uptime
- Zero data loss

**Error Budget:**

- 0.1% error budget per month
- If exceeded: stop feature work, focus on reliability

## Part 15: Cost Analysis

**Aadvik:** “What’s the infrastructure cost for running a debit card processing system at this scale?”

**Sara:** “Let me break down the infrastructure costs. I’ll use AWS pricing as reference.”

### ⚠️ Important Cost Disclaimer

> The cost estimates provided below are **rough approximations and assumptions** based on publicly available pricing information and typical cloud provider rates. These numbers are **NOT actual billing amounts** and should be treated as **illustrative estimates only**.

### A. Infrastructure Components

**1. Compute (EC2/ECS):**

- Authorization services: 20 instances (c5.2xlarge) = ~$3,000/month
- Bank integration services: 10 instances (c5.xlarge) = ~$1,500/month
- **Total Compute: ~$4,500/month**

**2. Database (RDS PostgreSQL):**

- Primary: db.r5.4xlarge (multi-AZ) = ~$2,000/month
- Read replicas: 3 × db.r5.2xlarge = ~$3,000/month
- **Total Database: ~$5,000/month**

**3. Caching (ElastiCache Redis):**

- 3 × cache.r5.xlarge = ~$1,500/month
- **Total Cache: ~$1,500/month**

**4. Messaging (Kafka/MSK):**

- 3 × kafka.m5.large = ~$500/month
- **Total Messaging: ~$500/month**

**5. Network & Data Transfer:**

- Data transfer: ~$1,000/month
- **Total Network: ~$1,000/month**

**6. Storage:**

- Transaction data: 42TB × 0.023/GB= 0.023/_GB_= 1,000/month
- **Total Storage: ~$1,000/month**

**Total Estimated Monthly Cost: ~$13,500/month**

**Note:** Actual costs vary significantly based on:

- Reserved instances (30–70% discount)
- Enterprise discounts
- Actual usage patterns
- Regional pricing differences
- Optimization strategies

## Part 16: Trade-offs & Future Improvements

**Aadvik:** “What trade-offs did you make? What would you improve?”

**Sara:** “Important trade-offs:”

**1. Balance Cache TTL: Accuracy vs Performance**

- **Chosen**: 30-second TTL for balance cache
- **Trade-off**: Slight risk of stale balance (very short window)
- **Mitigation**: Invalidate cache immediately after transaction
- **Benefit**: Reduced bank API calls, improved latency

**2. PIN Verification Cache: Security vs Performance**

- **Chosen**: 5-minute TTL for PIN validation cache
- **Trade-off**: Slight security risk (very short window)
- **Mitigation**: Short TTL, invalidate on PIN change
- **Benefit**: Reduced bank API calls, improved latency

**3. Bank Protocol Abstraction: Complexity vs Flexibility**

- **Chosen**: Adapter pattern for multiple protocols
- **Trade-off**: More complex codebase
- **Mitigation**: Clear interface, good documentation
- **Benefit**: Support multiple banks with different protocols

**4. Transaction Limits: Real-Time vs Performance**

- **Chosen**: Real-time limit checking
- **Trade-off**: Additional database queries
- **Mitigation**: Cache limit usage, async updates
- **Benefit**: Accurate limit enforcement

**Aadvik:** “What would you improve if you had more time?”

**Sara:** “Additional improvements:

1. **Advanced Fraud Detection**: ML-based real-time fraud detection
2. **Multi-Region Deployment**: Deploy in multiple regions for resilience
3. **Predictive Scaling**: ML-based prediction of transaction volume
4. **Advanced Analytics**: Real-time transaction analytics dashboard
5. **A/B Testing**: Test different limit strategies
6. **Cost Optimization**: More aggressive auto-scaling and spot instances
7. **Direct Bank Integration**: Optimize bank integration for lower latency”

## Summary

**Key Takeaways:**

1. **PIN Security** — Never store plaintext PIN, encrypt at every step
2. **Real-Time Balance Checks** — Check balance before every transaction
3. **Bank Integration** — Adapter pattern for multiple bank protocols
4. **Transaction Limits** — Enforce daily, per-transaction, withdrawal limits
5. **Transaction Reversal** — Handle failed transactions and reversals
6. **High Availability** — Circuit breakers, retries, failover

**System Handles:**

- 500 million transactions per month
- 10,000+ TPS (peak)
- 50 million cardholders
- 100+ bank integrations
- Sub-1-second authorization
- 99.99% availability

**Architecture Highlights:**

- **PIN encryption** for security
- **Real-time balance checks** for accuracy
- **Bank adapter framework** for flexibility
- **Transaction limits** for fraud prevention
- **Comprehensive monitoring** with SLOs

**This architecture powers debit card processing at massive scale with real-time balance checks and bank integration!**