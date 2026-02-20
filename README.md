# contract45.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

// Base network logger smart contract
contract Contract45 {
    uint public calls;

    function logCall() public {
        calls++;
    }
}
