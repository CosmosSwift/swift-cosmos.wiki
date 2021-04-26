# StakingHooks

/ DistributionKeeper expected distribution keeper (noalias)
/ AccountKeeper defines the expected account keeper (noalias)
/ SupplyKeeper defines the expected supply Keeper (noalias)
/ ValidatorSet expected properties for the set of all validators (noalias)
/ DelegationSet expected properties for the set of all delegations for a particular (noalias)

``` swift
public protocol StakingHooks 
```

## Requirements

### afterValidatorCreated(request:​validatorAddress:​)

``` swift
func afterValidatorCreated(
        request: Request,
        validatorAddress: ValidatorAddress
    )
```

### beforeValidatorModified(request:​validatorAddress:​)

``` swift
func beforeValidatorModified(
        request: Request,
        validatorAddress: ValidatorAddress
    )
```

### afterValidatorRemoved(request:​consensusAddress:​validatorAddress:​)

``` swift
func afterValidatorRemoved(
        request: Request,
        consensusAddress: ConsensusAddress,
        validatorAddress: ValidatorAddress
    )
```

### afterValidatorBonded(request:​consensusAddress:​validatorAddress:​)

``` swift
func afterValidatorBonded(
        request: Request,
        consensusAddress: ConsensusAddress,
        validatorAddress: ValidatorAddress
    )
```

### afterValidatorBeginUnbonding(request:​consensusAddress:​validatorAddress:​)

``` swift
func afterValidatorBeginUnbonding(
        request: Request,
        consensusAddress: ConsensusAddress,
        validatorAddress: ValidatorAddress
    )
```

### beforeDelegationCreated(request:​delegationAddress:​validatorAddress:​)

``` swift
func beforeDelegationCreated(
        request: Request,
        delegationAddress: AccountAddress,
        validatorAddress: ValidatorAddress
    )
```

### beforeDelegationSharesModified(request:​delegationAddress:​validatorAddress:​)

``` swift
func beforeDelegationSharesModified(
        request: Request,
        delegationAddress: AccountAddress,
        validatorAddress: ValidatorAddress
    )
```

### beforeDelegationRemoved(request:​delegationAddress:​validatorAddress:​)

``` swift
func beforeDelegationRemoved(
        request: Request,
        delegationAddress: AccountAddress,
        validatorAddress: ValidatorAddress
    )
```

### afterDelegationModified(request:​delegationAddress:​validatorAddress:​)

``` swift
func afterDelegationModified(
        request: Request,
        delegationAddress: AccountAddress,
        validatorAddress: ValidatorAddress
    )
```

### beforeValidatorSlashed(request:​validatorAddress:​fraction:​)

``` swift
func beforeValidatorSlashed(
        request: Request,
        validatorAddress: ValidatorAddress,
        fraction: Decimal
    )
```
