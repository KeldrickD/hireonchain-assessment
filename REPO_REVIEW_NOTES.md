# Repository Review Notes

## Architectural issues
- Mixed and inconsistent domain models across backend and blockchain boundaries (e.g., `Job` uses `price`/`assignedTo` while contracts use `budget`/`freelancer`).
- Duplicate and overlapping route/auth structures (`routes/contracts.js` vs `routes/contractRoutes.js`, and separate auth helpers in `utils/auth.js` and `middleware/authMiddleware.js`).
- Large files include historical commented-out implementations, indicating unstable boundaries and making maintenance harder.

## Weak separation of concerns
- Controller layer directly handles persistence, auth assumptions, and blockchain-oriented fields without a service abstraction.
- Frontend contract utilities mix wallet transaction orchestration and backend API writes in the same helpers.
- API client usage is inconsistent (centralized `api` client exists, but `axios` is also used directly).

## Refactor priority
- First refactor should align job/contract schemas and route/auth modules to one canonical model and one auth middleware path.
- This removes immediate runtime bugs and establishes a base for secure escrow lifecycle validation.

## Escrow security risks
- Off-chain contract status updates accept arbitrary state/signature values without strict transition guards or on-chain verification.
- Contract read endpoint can return contract data by ID without enforcing party membership checks.
- On-chain dispute opening does not validate milestone existence/status before disputing.
- On-chain dispute resolution performs direct lamport mutations via unchecked accounts, increasing risk surface versus stricter CPI/account-owner validation patterns.
