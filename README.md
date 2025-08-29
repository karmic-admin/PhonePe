# PhonePe Frontend Migration Analysis
## Security, Architecture & Zero-Trust Implications

**Document Version:** 1.0  
**Date:** August 29, 2025  
**Author:** KarmicDD Development Team  
**Purpose:** Analysis for PhonePe Support Team regarding frontend API integration requirements

---

## Executive Summary

This document analyzes the implications of moving PhonePe Standard Checkout API calls from our backend to frontend JavaScript, as requested by PhonePe Support to resolve INTERNAL_SECURITY_BLOCK errors. We detail current vs. proposed architectures, security implications, and zero-trust verification impact.

---

## Current Architecture (Backend-Initiated)

### Current Payment Flow

```mermaid
sequenceDiagram
    participant U as User Browser
    participant F as Frontend (karmicdd.clarigenai.com)
    participant B as Backend (mvp-01.onrender.com)
    participant P as PhonePe API
    participant W as PhonePe Webhook

    U->>F: Click "Pay Now"
    F->>B: POST /api/payment/initiate (JWT + CSRF)
    B->>B: Validate user, create payment record
    B->>P: POST /checkout/v2/pay (OAuth Bearer)
    P->>B: Return {orderId, redirectUrl}
    B->>B: Store payment with INITIATED status
    B->>F: Return {redirectUrl, merchantOrderId}
    F->>U: Redirect to PhonePe redirectUrl
    U->>P: Complete payment on PhonePe
    P->>W: Send webhook to backend
    W->>B: POST /webhook (Basic Auth + X-VERIFY)
    B->>B: Update payment status
    B->>P: GET /order/status (verify webhook)
    P->>B: Return order details
    B->>F: Payment status available via polling
```

### Current Security Features

1. **Backend Authentication**: OAuth 2.0 client credentials with PhonePe
2. **User Authentication**: JWT tokens for API access
3. **CSRF Protection**: Tokens prevent cross-site attacks
4. **Webhook Security**: Basic Auth + optional signature verification
5. **Zero-Trust Verification**: Triple verification system:
   - Webhook notification
   - Status polling verification
   - Settlement verification

### Current Environment Variables (Backend)
```bash
PHONEPE_MERCHANT_ID=<merchant_id>
PHONEPE_CLIENT_ID=<client_id>
PHONEPE_CLIENT_SECRET=<client_secret>  # SENSITIVE
PHONEPE_CLIENT_VERSION=1
PHONEPE_ENVIRONMENT=production
FRONTEND_URL=https://karmicdd.clarigenai.com
BACKEND_URL=https://mvp-01.onrender.com
```

---

## Proposed Architecture (Frontend-Initiated)

### Proposed Payment Flow

```mermaid
sequenceDiagram
    participant U as User Browser
    participant F as Frontend (karmicdd.clarigenai.com)
    participant B as Backend (mvp-01.onrender.com)
    participant P as PhonePe API
    participant W as PhonePe Webhook

    U->>F: Click "Pay Now"
    F->>B: POST /api/payment/prepare (JWT + CSRF)
    B->>B: Validate user, create payment record
    B->>F: Return {merchantOrderId, paymentConfig}
    F->>P: POST /checkout/v2/pay (OAuth Bearer)
    P->>F: Return {orderId, redirectUrl}
    F->>B: POST /api/payment/confirm (merchantOrderId, orderId)
    B->>B: Update payment with PhonePe orderId
    F->>U: Redirect to PhonePe redirectUrl
    U->>P: Complete payment on PhonePe
    P->>W: Send webhook to backend
    W->>B: POST /webhook (Basic Auth + X-VERIFY)
    B->>B: Update payment status
    B->>P: GET /order/status (verify webhook)
    P->>B: Return order details
    B->>F: Payment status available via polling
```

### Required Frontend Environment Variables
```javascript
// Frontend .env (PUBLIC - exposed to browser)
VITE_PHONEPE_MERCHANT_ID=<merchant_id>
VITE_PHONEPE_CLIENT_ID=<client_id>
VITE_PHONEPE_CLIENT_SECRET=<client_secret>  // ⚠️ SECURITY RISK
VITE_PHONEPE_ENVIRONMENT=production
VITE_BACKEND_URL=https://mvp-01.onrender.com
```

---

## Security Implications Analysis

### 🔴 CRITICAL SECURITY RISKS

#### 1. **Exposed Client Credentials**
- **Risk**: `PHONEPE_CLIENT_SECRET` must be in frontend environment variables
- **Impact**: Secrets visible in browser developer tools, source code, and network requests
- **Exposure**: Any user can extract and misuse PhonePe credentials
- **Mitigation**: None effective - frontend credentials are inherently public

#### 2. **Client-Side API Key Management**
- **Risk**: OAuth tokens stored/managed in browser JavaScript
- **Impact**: Token theft via XSS, browser extensions, or malicious scripts
- **Exposure**: Unauthorized payment initiation using stolen tokens

#### 3. **Reduced Request Integrity**
- **Risk**: Payment requests originate from user's browser
- **Impact**: Users can modify payment amounts, merchant IDs, or other parameters
- **Exposure**: Fraudulent transactions, amount manipulation

### 🟡 MODERATE SECURITY CONCERNS

#### 4. **CORS Configuration Required**
- **Risk**: Must whitelist PhonePe domains for API calls
- **Impact**: Broader attack surface for cross-origin requests
- **Mitigation**: Strict CORS policies, but complexity increases

#### 5. **Network Visibility**
- **Risk**: All PhonePe API calls visible in browser network tab
- **Impact**: Easier reverse engineering of payment flow
- **Exposure**: Business logic and API patterns exposed

### 🟢 SECURITY BENEFITS

#### 6. **Domain Verification**
- **Benefit**: PhonePe can verify requests originate from whitelisted domain
- **Impact**: Prevents unauthorized domain usage
- **Result**: Resolves INTERNAL_SECURITY_BLOCK issues

---

## Zero-Trust Verification Impact

### Current Zero-Trust Flow (Backend)
```mermaid
graph TD
    A[Payment Initiated] --> B[Backend Creates Record]
    B --> C[PhonePe API Call]
    C --> D[Payment Status: INITIATED]
    D --> E[Webhook Received]
    E --> F[Webhook Verification]
    F --> G[Status API Verification]
    G --> H[Settlement Verification]
    H --> I[Payment Status: COMPLETED]
    
    style B fill:#e1f5fe
    style F fill:#e8f5e8
    style G fill:#e8f5e8
    style H fill:#e8f5e8
```

### Proposed Zero-Trust Flow (Frontend)
```mermaid
graph TD
    A[Payment Initiated] --> B[Frontend Prepares]
    B --> C[Frontend PhonePe API Call]
    C --> D[Backend Confirmation]
    D --> E[Payment Status: INITIATED]
    E --> F[Webhook Received]
    F --> G[Webhook Verification]
    G --> H[Status API Verification]
    H --> I[Settlement Verification]
    I --> J[Payment Status: COMPLETED]
    
    style C fill:#ffebee
    style D fill:#fff3e0
    style G fill:#e8f5e8
    style H fill:#e8f5e8
    style I fill:#e8f5e8
```

### Zero-Trust Verification Status

| Verification Level | Current (Backend) | Proposed (Frontend) | Impact |
|-------------------|-------------------|-------------------|---------|
| **Webhook Verification** | ✅ Maintained | ✅ Maintained | No change |
| **Status Polling** | ✅ Backend-controlled | ✅ Backend-controlled | No change |
| **Settlement Verification** | ✅ Backend-controlled | ✅ Backend-controlled | No change |
| **Request Integrity** | ✅ Server-side validation | ❌ Client-side origin | **Degraded** |
| **Credential Security** | ✅ Server-side secrets | ❌ Client-side exposed | **Severely degraded** |

---

## Implementation Complexity Analysis

### Backend Changes Required

#### 1. **New API Endpoints**
```typescript
// New endpoints needed
POST /api/payment/prepare     // Prepare payment, return config
POST /api/payment/confirm     // Confirm PhonePe response
GET  /api/payment/config      // Return PhonePe config for frontend
```

#### 2. **Modified Payment Flow**
- Split payment initiation into prepare/confirm steps
- Validate frontend-provided PhonePe responses
- Maintain audit trail with frontend interaction points

### Frontend Changes Required

#### 1. **PhonePe SDK Integration**
```javascript
// Frontend PhonePe integration
import PhonePeSDK from 'phonepe-sdk'; // If available

const initiatePayment = async () => {
  const config = await fetch('/api/payment/prepare');
  const phonePeResponse = await PhonePeSDK.initiatePayment(config);
  await fetch('/api/payment/confirm', { body: phonePeResponse });
};
```

#### 2. **Environment Configuration**
- Expose PhonePe credentials in build environment
- Handle OAuth token management in browser
- Implement proper error handling for API failures

---

## Risk Mitigation Strategies

### 🔒 **Enhanced Security Measures**

#### 1. **Payment Amount Validation**
```typescript
// Backend validation
export const validatePaymentRequest = (frontendData: any, backendRecord: any) => {
  if (frontendData.amount !== backendRecord.expectedAmount) {
    throw new Error('Amount mismatch detected');
  }
  if (frontendData.merchantId !== process.env.PHONEPE_MERCHANT_ID) {
    throw new Error('Merchant ID mismatch detected');
  }
};
```

#### 2. **Request Signing**
```typescript
// Frontend request signing
const signedRequest = {
  ...paymentData,
  signature: await createHMAC(paymentData, userSession.signingKey),
  timestamp: Date.now()
};
```

#### 3. **Short-lived Tokens**
```typescript
// Backend: Generate short-lived PhonePe tokens
export const generatePaymentToken = (userId: string) => {
  return jwt.sign({ userId, purpose: 'payment' }, secret, { expiresIn: '5m' });
};
```

### 🚨 **Monitoring & Alerting**

#### 1. **Frontend Security Monitoring**
- Monitor for credential extraction attempts
- Alert on unusual payment patterns
- Track failed payment validations

#### 2. **API Call Monitoring**
- Log all frontend → PhonePe API calls
- Monitor for parameter manipulation
- Alert on mismatched confirmations

---

## Alternative Solutions

### Option 1: **Proxy Architecture**
```mermaid
graph LR
    F[Frontend] --> P[Payment Proxy]
    P --> B[Backend Validation]
    P --> PP[PhonePe API]
    B --> D[Database]
```

**Benefits:**
- Keeps credentials on server
- Maintains request integrity
- PhonePe sees requests from correct domain

**Implementation:**
- Deploy proxy on same domain as frontend
- Proxy validates and forwards requests
- Maintains current security model

### Option 2: **Subdomain Backend**
```mermaid
graph LR
    F[karmicdd.clarigenai.com] --> B[api.karmicdd.clarigenai.com]
    B --> PP[PhonePe API]
```

**Benefits:**
- Keeps current architecture
- Same domain for PhonePe validation
- No credential exposure

**Implementation:**
- Move backend to subdomain of whitelisted domain
- Update DNS and SSL certificates
- Minimal code changes required

---

## Recommendations

### 🥇 **Primary Recommendation: Subdomain Migration**

**Migrate backend to**: `api.karmicdd.clarigenai.com`

**Benefits:**
- ✅ Maintains current security model
- ✅ Resolves PhonePe domain requirements
- ✅ Minimal code changes
- ✅ No credential exposure
- ✅ Preserves zero-trust verification

**Implementation Steps:**
1. Configure subdomain DNS
2. Deploy backend to subdomain
3. Update environment variables
4. Test payment flow
5. Update PhonePe webhook URLs

### 🥈 **Secondary Recommendation: Enhanced Frontend Integration**

If subdomain migration is not possible:

**Security Requirements:**
- Implement request signing
- Add real-time fraud detection
- Enhanced monitoring and alerting
- Regular security audits

**Zero-Trust Enhancements:**
- Multiple validation checkpoints
- Cryptographic verification of all requests
- Immutable audit trail

---

## Questions for PhonePe Team

1. **Domain Flexibility**: Would whitelisting our backend subdomain (`api.karmicdd.clarigenai.com`) resolve the INTERNAL_SECURITY_BLOCK while maintaining our current secure architecture?

2. **Credential Security**: How does PhonePe recommend protecting client secrets in frontend JavaScript environments?

3. **Request Validation**: What validation mechanisms does PhonePe implement to prevent payment parameter manipulation in frontend-initiated requests?

4. **Zero-Trust Compatibility**: Are there PhonePe features that support additional verification layers when using frontend integration?

5. **Webhook Security**: Will webhook endpoints continue to work from our backend domain (`mvp-01.onrender.com`) if payment initiation moves to frontend?

---

## Conclusion

Moving PhonePe API calls to the frontend introduces significant security risks, particularly credential exposure and reduced request integrity. The subdomain migration approach would resolve PhonePe's domain requirements while maintaining our zero-trust security model.

We recommend discussing the subdomain approach with PhonePe before implementing frontend integration, as it provides the best balance of compliance and security.

---

**Contact Information:**  
KarmicDD Development Team  
Email: dev@karmicdd.com  
GitHub: https://github.com/KarmicDD/MVP-01
