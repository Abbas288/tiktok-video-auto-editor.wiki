## Traceability

Test cases are derived from requirements, which are derived from user flows. Each level narrows the scope:

```
User Flow (Design)         →  Requirement (Requirements)  →  Test Case (Test Specification)
─────────────────────────────────────────────────────────────────────────────────────────
UF-1 Register an account   →  BR-1 User authentication    →  TC1.1 Successful registration
                                                           →  TC1.2 Registration — duplicate email
                                                           →  TC1.3 Registration — short password
```

A user flow describes *what the user does*. A requirement formalises *what the system must support*. A test case verifies *that it actually works* with specific input and expected output.

---

## Test plan

*Brief description of your testing strategy — what will be tested, how, and with what tools.*

| Aspect | Description |
|---|---|
| Testing tools | |
| Automated testing | Yes / No — which framework? |
| Manual testing | Yes / No |
| Untested parts | |

## Test suites

Coverage matrix — which requirements does each test cover?

| Test | BR-1 | BR-2 | BR-3 |
|---|---|---|---|
| TC1.1 | ✓ | | |
| TC1.2 | ✓ | | |
| TC1.3 | ✓ | | |
| **Coverage** | 3 cases | | |

## Test cases

### TC1.1 Successful registration

**Requirement:** BR-1  
**Precondition:** No account exists for `testuser@example.com`. App is running and the registration page is open.

#### Steps
1. Enter `testuser@example.com` in the email field
2. Enter `Secret123` in the password field
3. Click **Register**

#### Expected result
- User is redirected to the application
- A success message is shown
- The user can now log in with the same credentials

---

### TC1.2 Registration blocked — duplicate email

**Requirement:** BR-1  
**Precondition:** An account for `testuser@example.com` already exists.

#### Steps
1. Enter `testuser@example.com` in the email field
2. Enter `Secret123` in the password field
3. Click **Register**

#### Expected result
- Registration is rejected
- An error message indicates the email is already in use
- No new account is created

---

### TC1.3 Registration blocked — password too short

**Requirement:** BR-1  
**Precondition:** No account exists for `testuser@example.com`.

#### Steps
1. Enter `testuser@example.com` in the email field
2. Enter `abc` in the password field
3. Click **Register**

#### Expected result
- Registration is rejected
- An error message states the password must be at least 8 characters
