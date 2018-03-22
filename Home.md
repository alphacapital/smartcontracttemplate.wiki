See http://solidity.readthedocs.io/en/v0.3.1/solidity-by-example.html on how to write solidity smart-contract

Sample Smart-Contract

> pragma solidity ^0.4.11;

>  contract Migrations {
>   address public owner;
>   uint public last_completed_migration;

>   modifier restricted() {
>     if (msg.sender == owner) _;
>   }

>   function Migrations() {
>     owner = msg.sender;
>   }

>   function setCompleted(uint completed) restricted {
>     last_completed_migration = completed;
>   }

>   function upgrade(address new_address) restricted {
>     Migrations upgraded = Migrations(new_address);
>     upgraded.setCompleted(last_completed_migration);
>   }
> }
