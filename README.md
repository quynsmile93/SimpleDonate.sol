# SimpleDonate.sol
SimpleDonate.sol
pragma solidity ^0.8.20;
contract SimpleDonate {
    mapping(address => uint) public donations;

    function donate() public payable {
        donations[msg.sender] += msg.value;
    }
}
