# Extensions on MultiStakingHooks

## Initializers

### `init(_:)`

``` swift
public init(_ hooks: StakingHooks...) 
```

## Methods

### `afterValidatorCreated(request:validatorAddress:)`

``` swift
public func afterValidatorCreated(request: Request, validatorAddress: ValidatorAddress) 
```

### `beforeValidatorModified(request:validatorAddress:)`

``` swift
public func beforeValidatorModified(request: Request, validatorAddress: ValidatorAddress) 
```

### `afterValidatorRemoved(request:consensusAddress:validatorAddress:)`

``` swift
public func afterValidatorRemoved(request: Request, consensusAddress: ConsensusAddress, validatorAddress: ValidatorAddress) 
```

### `afterValidatorBonded(request:consensusAddress:validatorAddress:)`

``` swift
public func afterValidatorBonded(request: Request, consensusAddress: ConsensusAddress, validatorAddress: ValidatorAddress) 
```

### `afterValidatorBeginUnbonding(request:consensusAddress:validatorAddress:)`

``` swift
public func afterValidatorBeginUnbonding(request: Request, consensusAddress: ConsensusAddress, validatorAddress: ValidatorAddress) 
```

### `beforeDelegationCreated(request:delegationAddress:validatorAddress:)`

``` swift
public func beforeDelegationCreated(request: Request, delegationAddress: AccountAddress, validatorAddress: ValidatorAddress) 
```

### `beforeDelegationSharesModified(request:delegationAddress:validatorAddress:)`

``` swift
public func beforeDelegationSharesModified(request: Request, delegationAddress: AccountAddress, validatorAddress: ValidatorAddress) 
```

### `beforeDelegationRemoved(request:delegationAddress:validatorAddress:)`

``` swift
public func beforeDelegationRemoved(request: Request, delegationAddress: AccountAddress, validatorAddress: ValidatorAddress) 
```

### `afterDelegationModified(request:delegationAddress:validatorAddress:)`

``` swift
public func afterDelegationModified(request: Request, delegationAddress: AccountAddress, validatorAddress: ValidatorAddress) 
```

### `beforeValidatorSlashed(request:validatorAddress:fraction:)`

``` swift
public func beforeValidatorSlashed(request: Request, validatorAddress: ValidatorAddress, fraction: Decimal) 
```
