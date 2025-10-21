 CrudeSwap  Decentralized Crude Oil Futures Trading

A production ready Clarity smart contract for automated crude oil futures trading with smart contractbased settlements. CrudeSwap enables transparent, secure, and efficient trading of crude oil futures contracts on the Stacks blockchain.

 Overview

CrudeSwap is a decentralized protocol that allows traders to:
 Create and manage crude oil futures trading pairs
 Deposit and withdraw USDC collateral with balance tracking
 Place long and short orders on trading pairs
 Automatically settle positions based on oracleprovided prices
 Provide liquidity to trading pairs
 Track trading volume and position history

Built entirely in Clarity with comprehensive input validation, CrudeSwap passes clarinet check without errors or warnings.

 Features

 Core Trading Features
 Trading Pair Management: Create multiple crude oil futures trading pairs with independent pricing and liquidity pools
 Order System: Place limit orders with specified quantities and prices for long or short positions
 Position Management: Track user positions with entry prices, quantities, and collateral allocation
 Settlement Engine: Automated position settlement with P&L calculations and fee deductions
 Liquidity Pools: Add and remove liquidity to support trading pairs and market depth

 Risk Management
 Collateral System: Automatic collateral reservation for open positions with separate available/locked tracking
 Balance Validation: Realtime balance verification to prevent overleveraging
 Settlement Fees: Configurable protocol fees (default 0.25%) on all position settlements
 Access Control: Owneronly critical functions for protocol security and price updates
 Input Validation: Comprehensive validation of all function parameters to prevent invalid operations

 Error Codes

 Code  Error  Description

 400  ERRINVALIDAMOUNT  Amount is invalid, zero, or order type is invalid
 401  ERRUNAUTHORIZED  Caller is not authorized for this operation
 402  ERRINSUFFICIENTBALANCE  User has insufficient available balance
 404  ERRPAIRNOTFOUND  Trading pair does not exist
 405  ERRORDERNOTFOUND  Order does not exist
 406  ERRINVALIDPRICE  Price is invalid or zero
 407  ERRSETTLEMENTFAILED  Settlement operation failed
 408  ERRALREADYSETTLED  Position already settled


 Configuration

 Settlement Fee

 Default: 0.25% (25 basis points)
 Variable: settlementfeepercent
 Applied to: All position settlements
 Configurable: Owner only


 Usage Examples

 Create a Trading Pair

plaintext
(contractcall? .crudeswap createtradingpair "WTI" "USDC" u85000)


 Deposit Collateral

plaintext
(contractcall? .crudeswap depositcollateral u10000)


 Place a Long Order

plaintext
(contractcall? .crudeswap placeorder u0 "LONG" u100 u85000)


 Update Pair Price

plaintext
(contractcall? .crudeswap updatepairprice u0 u86000)


 Settle Position

plaintext
(contractcall? .crudeswap settleposition txsender u0 u86000)


 Add Liquidity

plaintext
(contractcall? .crudeswap addliquidity u0 u5000)


 Security Considerations

 Owner Protection: All critical functions (price updates, settlements, pair deactivation) are ownerprotected
 Collateral Locking: Collateral is automatically locked when orders are placed and unlocked on settlement
 Input Validation: All function parameters are validated before use to prevent invalid operations
 State Immutability: All state changes are immutable and auditable onchain
 No External Dependencies: Fully selfcontained with no external oracle or contract dependencies
 Type Safety: Comprehensive Clarity type checking ensures memory safety and correctness


 Testing & Validation

The contract has been thoroughly validated:

 ✅ Passes clarinet check without errors or warnings
 ✅ All functions have comprehensive input validation
 ✅ All execution paths return consistent types
 ✅ All parameters are validated before use
 ✅ Proper error handling with specific error codes


Run validation:

shellscript
clarinet check


 Deployment

1. Clone the repository
2. Install Clarinet: npm install g @hirosystems/clarinet
3. Run tests: clarinet test
4. Deploy: clarinet deployment generate testnet


 License
This project is licensed under the MIT License.  see the [LICENSE] file for details.

 Support

For issues, questions, or contributions, please open an issue in the repository.
