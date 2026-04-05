# Simple-Bridge-with-Fee
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract BaseBridgeV2 is Ownable {
    IERC20 public token;
    uint256 public feePercent = 100; // 1%
    mapping(uint256 => bool) public processed;

    event BridgedOut(address from, uint256 amount, uint256 destChain);
    event BridgedIn(address to, uint256 amount);

    constructor(address _token) {
        token = IERC20(_token);
    }

    function bridgeOut(uint256 amount, uint256 destChain) external {
        uint256 fee = (amount * feePercent) / 10000;
        token.transferFrom(msg.sender, address(this), amount);
        token.transfer(owner(), fee);
        emit BridgedOut(msg.sender, amount - fee, destChain);
    }

    function bridgeIn(address to, uint256 amount, uint256 nonce) external onlyOwner {
        require(!processed[nonce], "Already processed");
        processed[nonce] = true;
        token.transfer(to, amount);
        emit BridgedIn(to, amount);
    }
}
