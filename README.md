# Simple-Bridge-Adapter
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

contract BaseBridgeAdapter {
    address public bridgeOperator;
    mapping(bytes32 => bool) public processedTxs;

    error NotOperator();
    error AlreadyProcessed();

    event BridgedIn(address indexed to, uint256 amount, bytes32 txHash);

    constructor(address _operator) {
        bridgeOperator = _operator;
    }

    function bridgeIn(address to, uint256 amount, bytes32 sourceTxHash) public {
        if (msg.sender != bridgeOperator) revert NotOperator();
        if (processedTxs[sourceTxHash]) revert AlreadyProcessed();

        processedTxs[sourceTxHash] = true;
        payable(to).transfer(amount);

        emit BridgedIn(to, amount, sourceTxHash);
    }
}
