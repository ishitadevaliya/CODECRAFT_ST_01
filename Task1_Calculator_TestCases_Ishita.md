# 🧪 QA Testing Report

## 👩‍💻 Tester Details
Name: Ishita Devaliya  
Role: QA Intern  

---

# 🌐 Part 1: Compatibility Testing Report

## Website Tested
https://dunizb.github.io/sCalc/

---

## Browsers Tested
- Google Chrome
- Mozilla Firefox
- Microsoft Edge

---

## Devices Tested
- Mobile (Android)
- Desktop (Windows)

---

## Test Scenarios
- Basic arithmetic operations
- Decimal and negative inputs
- Division by zero
- UI responsiveness

---

## ✅ Observations
- All arithmetic operations are working correctly  
- Decimal and negative values are handled properly  
- Division by zero returns "Infinity" instead of displaying an error message  
- Application performs calculations quickly without delay  
- UI is responsive across devices  
- No layout issues found  
- No broken functionality observed  

---

## 💡 Recommendations
- Add proper error handling for division by zero  
- Improve input validation  
- Enhance mobile responsiveness  

---

## 🎯 Conclusion
The calculator application is functioning correctly across all tested browsers and devices with no critical issues. Minor improvement is suggested for division by zero handling.

---

# 🧮 Part 2: Calculator Test Cases

## 📌 Introduction
This document contains detailed test cases for a calculator application.  
It verifies arithmetic operations, edge cases, and UI behavior.

---

## 🔹 TC_001: Basic Addition  
**Description:** Verify addition of two positive integers  
**Preconditions:** Calculator is ready  
**Steps:** Click `5` → `+` → `3` → `=`  
**Expected:** 8  
**Actual:** 8  
**Status:** Pass  

---

## 🔹 TC_002: Subtraction with Negative Result  
**Description:** Verify subtraction resulting in negative value  
**Steps:** Click `2` → `-` → `5` → `=`  
**Expected:** -3  
**Actual:** -3  
**Status:** Pass  

---

## 🔹 TC_003: Decimal Multiplication  
**Description:** Verify multiplication with decimal numbers  
**Steps:** Click `2.5` → `×` → `2` → `=`  
**Expected:** 5  
**Actual:** 5  
**Status:** Pass  

---

## 🔹 TC_004: Division  
**Description:** Verify division operation  
**Steps:** Click `9` → `÷` → `3` → `=`  
**Expected:** 3  
**Actual:** 3  
**Status:** Pass  

---

## 🔹 TC_005: Division by Zero  
**Description:** Verify handling of division by zero  
**Steps:** Click `10` → `÷` → `0` → `=`  
**Expected:** Error message  
**Actual:** Infinity  
**Status:** Fail  

---

## 🔹 TC_006: Operator Precedence (BODMAS)  
**Description:** Verify order of operations  
**Steps:** Enter `10 + 2 × 3` → `=`  
**Expected:** 16  
**Actual:** 16  
**Status:** Pass  

---

## 🔹 TC_007: Invalid Operator Input  
**Description:** Verify handling of multiple operators  
**Steps:** Click `5` → `+` → `+` → `3` → `=`  
**Expected:** Error or prevention  
**Actual:** Ignores extra operator  
**Status:** Pass  

---

## 🔹 TC_008: Clear Button  
**Description:** Verify reset functionality  
**Steps:** Click `123` → `C`  
**Expected:** Display cleared  
**Actual:** Cleared  
**Status:** Pass  

---

## 🔹 TC_009: Continuous Calculation  
**Description:** Verify chained operations  
**Steps:** `5 + 5 =` → `+ 10 =`  
**Expected:** 20  
**Actual:** 20  
**Status:** Pass  

---

## 🔹 TC_010: Large Numbers  
**Description:** Verify large inputs  
**Steps:** `999999 × 999 =`  
**Expected:** Correct result  
**Actual:** Correct result  
**Status:** Pass  

---

## 🔹 TC_011: Leading Zeros  
**Description:** Verify leading zeros  
**Steps:** `0005 + 2 =`  
**Expected:** 7  
**Actual:** 7  
**Status:** Pass  

---

## 🔹 TC_012: Button Responsiveness  
**Description:** Verify buttons work  
**Steps:** Click all buttons  
**Expected:** Proper response  
**Actual:** Working correctly  
**Status:** Pass  

---

## 🔹 TC_013: Rapid Input  
**Description:** Verify fast input stability  
**Steps:** Press buttons quickly  
**Expected:** No crash  
**Actual:** No crash  
**Status:** Pass  

---

## 🔹 TC_014: Display Overflow  
**Description:** Verify long number display  
**Steps:** Enter 15+ digits  
**Expected:** No break  
**Actual:** Works properly  
**Status:** Pass  

---

## 🔹 TC_015: Equal Without Input  
**Description:** Verify behavior without input  
**Steps:** Click `=`  
**Expected:** 0 or no change  
**Actual:** 0  
**Status:** Pass  

---

## 📊 Summary
Total Test Cases: 15  
Passed: 14  
Failed: 1  

**Overall Status:** Application is stable but needs improvement in division by zero handling.