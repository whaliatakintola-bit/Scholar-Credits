# Scholar Recognition Protocol

A decentralized system for tracking and incentivizing academic contributions through reputation tokens on the Stacks blockchain.

## Overview

The Scholar Recognition Protocol implements a reputation-based reward system for academic activities. Scholars earn fungible reputation tokens for various contributions including peer evaluations, citations, feedback, publications, and research collaborations. The protocol features a staking mechanism for evaluators and a consensus-based validation system.

## Features

- Fungible reputation token system (scholar-reputation-points)
- Multiple reward categories for academic contributions
- Stake-based evaluation system with consensus validation
- Comprehensive activity tracking for scholars
- On-chain reputation scoring and ranking

## Token Economics

### Reward Amounts

- Peer Evaluation: 100 tokens
- Academic Citation: 50 tokens
- Constructive Feedback: 25 tokens
- Publication Contribution: 200 tokens
- Research Collaboration: 75 tokens

### Staking Requirements

- Minimum Stake: 1,000 tokens
- Consensus Threshold: 3 validators
- Maximum Validators per Evaluation: 10

### Rating System

- Minimum Rating: 1
- Maximum Rating: 5

## Contract Functions

### Administrative Functions

#### initialize-reputation-tokens

Mints initial reputation tokens to a recipient address. Only callable by contract administrator.

Parameters:
- recipient-address (principal): Address to receive tokens
- token-amount (uint): Amount of tokens to mint

Returns: Token amount minted

### Reward Allocation Functions

#### allocate-peer-evaluation-reward

Awards tokens for conducting peer evaluations.

Parameters:
- evaluator-address (principal): Address of the evaluator
- publication-identifier (uint): ID of the evaluated publication

Returns: Reward amount (100 tokens)

#### allocate-citation-reward

Awards tokens when a scholar's work is cited.

Parameters:
- author-address (principal): Address of the cited author
- citing-publication-identifier (uint): ID of the citing publication

Returns: Reward amount (50 tokens)

#### allocate-feedback-reward

Awards tokens for providing constructive feedback.

Parameters:
- contributor-address (principal): Address of the feedback provider
- feedback-identifier (uint): ID of the feedback submission

Returns: Reward amount (25 tokens)

#### allocate-publication-reward

Awards tokens for publishing academic work.

Parameters:
- author-address (principal): Address of the author
- publication-identifier (uint): ID of the publication

Returns: Reward amount (200 tokens)

#### allocate-collaboration-reward

Awards tokens for research collaboration.

Parameters:
- collaborator-address (principal): Address of the collaborator
- project-identifier (uint): ID of the collaboration project

Returns: Reward amount (75 tokens)

### Staking Functions

#### deposit-evaluation-stake

Deposits tokens as stake for evaluation privileges.

Parameters:
- stake-amount (uint): Amount of tokens to stake (minimum 1,000)

Returns: Staked amount

#### withdraw-staked-tokens

Withdraws previously staked tokens.

Parameters:
- withdrawal-amount (uint): Amount of tokens to withdraw

Returns: Withdrawn amount

### Evaluation Functions

#### register-publication-evaluation

Submits an evaluation for a publication with staked tokens.

Parameters:
- publication-identifier (uint): ID of the publication being evaluated
- quality-rating (uint): Quality rating (1-5)
- evaluation-commentary (string-ascii 500): Evaluation comments
- stake-amount (uint): Amount of tokens to stake for this evaluation

Returns: Evaluation identifier

#### validate-evaluation-submission

Validates a submitted evaluation. Requires minimum stake. Awards rewards when consensus is reached.

Parameters:
- evaluation-identifier (uint): ID of the evaluation to validate
- validation-approval (bool): Approval status

Returns: Success indicator

## Read-Only Functions

### query-reputation-balance

Retrieves the reputation token balance for a scholar.

Parameters:
- scholar-address (principal): Address to query

Returns: Token balance

### query-scholar-activity

Retrieves detailed activity record for a scholar.

Parameters:
- scholar-address (principal): Address to query

Returns: Activity record containing:
- peer-evaluation-count
- citation-count
- feedback-contribution-count
- publication-count
- collaboration-count
- aggregate-reputation-score

### query-staked-balance

Retrieves the staked token balance for a scholar.

Parameters:
- scholar-address (principal): Address to query

Returns: Staked balance

### query-evaluation-record

Retrieves details of a specific evaluation.

Parameters:
- evaluation-identifier (uint): Evaluation ID

Returns: Evaluation record containing:
- evaluator-address
- quality-rating
- staked-token-amount
- evaluation-commentary
- block-height-timestamp
- validation-status

### query-validation-status

Retrieves consensus validation status for an evaluation.

Parameters:
- evaluation-identifier (uint): Evaluation ID

Returns: Consensus record containing:
- validator-addresses (list)
- total-validator-count
- consensus-achieved (bool)

### query-system-metrics

Retrieves overall system statistics.

Returns:
- total-contributions: Total number of contributions across all categories
- total-evaluations: Total number of evaluations submitted
- circulating-token-supply: Total supply of reputation tokens

### compute-reputation-score

Calculates the total reputation score for a scholar based on their activities.

Parameters:
- scholar-address (principal): Address to calculate score for

Returns: Computed reputation score

### compute-contributor-ranking

Calculates a ranking score based on total number of contributions.

Parameters:
- scholar-address (principal): Address to calculate ranking for

Returns: Total contribution count across all categories

## Data Structures

### Scholar Activity Records

Tracks comprehensive activity metrics for each scholar:
- peer-evaluation-count: Number of peer evaluations conducted
- citation-count: Number of citations received
- feedback-contribution-count: Number of feedback submissions
- publication-count: Number of publications
- collaboration-count: Number of collaborations
- aggregate-reputation-score: Cumulative reputation score

### Publication Evaluation Records

Stores detailed information about each evaluation:
- evaluator-address: Address of the evaluator
- quality-rating: Quality score (1-5)
- staked-token-amount: Amount staked for this evaluation
- evaluation-commentary: Evaluation comments (max 500 characters)
- block-height-timestamp: Block height when evaluation was submitted
- validation-status: Whether evaluation has been validated

### Evaluation Consensus Tracking

Manages validation consensus process:
- validator-addresses: List of validators (max 10)
- total-validator-count: Number of validators who have validated
- consensus-achieved: Whether consensus threshold has been reached

## Error Codes

- ERR-UNAUTHORIZED-ACCESS (100): Unauthorized access attempt
- ERR-INSUFFICIENT-TOKEN-BALANCE (101): Insufficient token balance
- ERR-INVALID-AMOUNT-PROVIDED (102): Invalid amount provided
- ERR-DUPLICATE-REVIEW-SUBMISSION (103): Duplicate review submission
- ERR-STAKE-BELOW-MINIMUM (104): Stake below minimum requirement
- ERR-REVIEW-DOES-NOT-EXIST (105): Review does not exist
- ERR-RATING-OUT-OF-RANGE (106): Rating outside valid range
- ERR-INVALID-PRINCIPAL (107): Invalid principal address
- ERR-INVALID-INPUT (108): Invalid input provided

## Security Considerations

### Access Control

- Token minting is restricted to contract administrator
- All reward functions validate principal addresses using is-standard check
- Staking requirements ensure evaluators have skin in the game

### Validation

- Quality ratings are bounded between 1 and 5
- Duplicate evaluations for the same publication are prevented
- Minimum stake requirements enforce commitment
- Consensus mechanism requires multiple validators for evaluation approval

### Staking Mechanism

- Evaluators must stake tokens before submitting evaluations
- Staked tokens are held by the contract
- Withdrawal is only permitted up to available staked balance
- Validators must maintain minimum stake to participate in validation