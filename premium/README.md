# FarmWatchBot Premium archive

FarmWatchBot used Windows CMD batch scripts to supervise GPU miners. Each variant reused the same watchdog structure with miner-specific commands and log patterns. It tracked process failures, accepted shares, hashrate and temperature, restarted failed miners, and switched between configured pools. The original paid service added a hosted Telegram relay with reports and remote administration.

This public edition preserves 14 local watchdog variants. The hosted relay, remote updater, activation and payment machinery are described here as history. The export contains the scripts and documentation. Third-party miners must be obtained separately from their publishers.

## Run a historical configuration

1. Use Windows CMD with Windows PowerShell available. Copy the appropriate `.bat` into a separate directory for its miner executable.
2. Run the watchdog once to generate its `Config_*.ini`. It exits after creating the file.
3. Edit `commandserver1` to use your own miner, pool and payout address. Configure secondary pools in sequence with `commandserver2` through `commandserver5` as needed.
4. Review the process and hardware options, then start the watchdog again. Set optional GPU and computer restart behavior explicitly.

PowerShell supplies the local timestamps formerly read through WMIC. Pool rotation uses the pools entered by the operator. An early temperature limit stops the miner and leaves the restart to the operator. The historical defaults and their present-day status are recorded in [the miner compatibility snapshot](MINER-STATUS.md).

## Verification

On Windows, all 14 variants created a fresh configuration, stopped when `commandserver1` was empty, and reached the local launch step with an inert test command. The test stopped at that step. Miner executables, GPU drivers, pool connections and share submission require separate verification.

The archive is distributed under the [repository license](../LICENSE). The current donation addresses, including `USDT (TRC20)`, are in the [project README](../README.md#donations).
