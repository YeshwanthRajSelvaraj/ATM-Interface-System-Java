# ATM simulator in Java Swing

A desktop exercise in account state, input handling and Swing event dispatch. Install a JDK with Swing support and use a graphical session.

## Run locally

```sh
git clone https://github.com/YeshwanthRajSelvaraj/ATM-Interface-System-Java.git
cd ATM-Interface-System-Java
javac -encoding UTF-8 -d out ATMSystem.java
java -cp out ATMSystem
```

## How the simulator works

```mermaid
flowchart LR
    Login[ATMGUI] --> Accounts[In-memory account map]
    Accounts --> Operations[ATMOperations]
    Operations --> Account[Deposit or withdraw]
    Account --> Balance[Refresh balance label]
    Operations -->|Log out| Login
```

The demo accounts are initialized inside `ATMSystem.java` in the `ATMGUI` constructor. Use the example details there only for this exercise. No bank connection, disk persistence or HTTP service is involved.

## Try it

Deposit 100, withdraw 40 and check that the displayed balance rises by 60. Log out, log in again and compare the balance. Restart the program to reset all account data. The example uses floating-point amounts and is unsuitable for real transactions.

---

If you find this project useful, please consider giving it a ⭐ star!
