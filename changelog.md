
# Changelog

## [8.43.1] – Sends & Retired Chains

Version 8.43.1 makes ZEC sends work again after Zcash's NU8 network upgrade.

### Fixed

- **Zcash:** ZEC sends work again after Zcash's NU8 network upgrade at block 3,685,000.

## [8.43.0] – Sends & Retired Chains

Version 8.43.0 makes Zcash sends and swap deposits clearer before you confirm, keeps an amount typed after Max, and adds notices for AXE, Blast, Clore, ILCoin and NEO Legacy.

### Updated

- **AXE:** ZelCore marks AXE as no longer maintained. You can still send your AXE out.
- **Blast:** The Blast network has shut down. Sending, balance updates and history updates are off for ETH on Blast and its tokens, and the history you already have stays. A notice explains what Blast announced and says you can export your private key.
- **Clore:** The Clore proof-of-work chain has ended, and its claim window closed in February 2026. Sending is off, and the notice links Clore's migration page. The Clore ERC-20 token carries no claim notice.
- **ILCoin:** The explorer ZelCore reads ILCoin from is offline, so balances, history and sending are paused for ILC. A notice explains this. Your ILC is not lost, and private key export works.
- **KCC Tokens:** KCC tokens on Kaspa are paused because the service ZelCore reads them from no longer answers.
- **NEO Legacy:** ZelCore cannot connect to the NEO Legacy network, so balances, history and sending are unavailable for NEO, GAS and NeoFish. Private key export works. Neo N3 is not affected.
- **Swap:** Coins on retired networks, and coins with a notice, are not offered in Swap. You can still swap AXE out.

### Fixed

- **Sends:** An amount you type after pressing Max stays as you typed it.
- **Zcash:** A fee you type below the network's minimum is flagged under the fee field, and Send stays off, before you enter your PIN. The "sat/B" line is hidden for ZEC because Zcash fees are not charged per byte.
- **Swaps:** A swap deposit is priced on your latest balance when the swap starts. If the fee changed since the summary you saw, ZelCore shows the new numbers and asks you to confirm again. If your balance cannot be refreshed, the swap stops with a message.
- **Swap Deposits:** A deposit that could not be sent is reported as not sent. If a Zcash deposit's fee is below the network minimum, the message shows the minimum and asks you to try again.
- **Usernames:** The warning for a username that is already taken is shown as an error.
- **Notifications:** Closing a notification closes only that notification, even if it moves as you tap.
- **Portfolio:** On a narrow window, the hide-zero option and the filter button move to a second row together, and a long label such as the German one stays on one line.
- **Retrieving Wallets:** The "Retrieving deterministic wallets" message has a close button. The retrieval keeps running after you close it.
- **XDC:** When an XDC server answers with an error, ZelCore tries the next server. A send that may already have reached the network is not sent again on another server.
- **Donations:** A donation on a Bitcoin-style send is paid from your coins on top of the network fee, so Zcash sends with a donation go through. Donations of 600 satoshis or less are left out.
- **Fusion Deposits:** If the network answers "nonce too low" for a deposit ZelCore just sent, ZelCore looks for that deposit on the network and reports it as sent or not sent based on what it finds. If it cannot tell, it says the deposit may still confirm. A deposit the bridge cannot record is shown when you open Fusion, once each time you start ZelCore, with its transaction ID and request number for support.
- **WalletConnect:** If ZelCore cannot read a dApp's session, it refuses to sign that session's requests.
- **NEAR:** Transaction history for NEAR and NEAR tokens, and the staking history in Earn, show each transaction's status from the NEAR network. Total Rewards in Earn shows what your stake has earned. History loads for accounts with many transactions.
- **Avalanche:** X-Chain and P-Chain balances show your current AVAX.
- **Stellar:** An account that is not funded yet shows a balance of 0, and your XLM balance is shown correctly when the account also holds other assets.
- Various UI/UX improvements and stability fixes
- Performance optimizations and general bug fixes

## [8.42.0] – Zcash & Fusion Swaps

Version 8.42.0 brings Zcash sends in line with the network's NU7 upgrade, makes Fusion swaps safer and clearer, and improves account deletion, sends, KMD rewards and WalletConnect requests.

### Updated

- **German:** The German translation uses the formal "Sie" throughout, and status messages read as statements.

### Fixed

- **Zcash:** ZEC sends work on Zcash's NU7 network upgrade (version 5 transactions) and pay the network's standard ZIP 317 fee.
- **FluxNodes and Flux ID:** When you copy a FluxNode identity key, a storage phrase or your Flux ID private key, the copy message leaves the secret out.
- **Deleting an Account:** Deleting your last account stays deleted after a restart. ZelCore tells you if the deletion could not be saved and clears the account's keys from memory right away.
- **Flux ID Sign-In:** Your Flux ID sign-in details are cleared when you log out and go only to servers ZelCore runs.
- **Fusion Swaps:** ZelCore shows the reason when the bridge refuses a quote and reports a reversed deposit as failed. A deposit that may have gone through is not called failed. A slow Kadena deposit, an Ethereum retry or a second tap on Confirm sends the deposit once.
- **Fusion Deposits:** If a deposit cannot be linked to its swap, for example because you closed the window or logged out, ZelCore remembers it for that account and links it the next time you open Fusion. If the bridge never received your deposit, ZelCore tells you to contact support.
- **Swap Limits:** When your amount is below a swap's minimum, the message names the minimum, and it stays steady while limits load.
- **Sends:** A pasted fee such as 1e-5 reads as 0.00001, and a half-typed or oversized number is cleared. Addresses written in all capitals are accepted where the format allows it. If a check before sending cannot finish, ZelCore tells you why.
- **Ravencoin Assets:** Asset sends are checked against your asset balance, and the RVN fee against your RVN balance, before you enter your PIN. Long asset names are shortened.
- **Broccoli (F3B):** Broccoli has its own ticker and price, and a much lighter logo.
- **KMD Rewards:** The rewards dialog finishes its calculation. A lookup that stalls times out and shows 0 with a message. The reward counts only confirmed incoming transactions. On Ledger, KMD uses the new Komodo explorer.
- **WalletConnect:** A request on a session with no remembered wallet uses the wallet the dApp was approved for. A request for a wallet the session was not approved for, for example after you deleted that wallet, is refused, so nothing is signed with the wrong wallet.
- **Coin Icons:** ZelCore retries icons that fail to load later and skips a web page returned in place of an icon.
- Various UI/UX improvements and stability fixes
- Performance optimizations and general bug fixes

## [8.41.1] – Security Hardening

Version 8.41.1 restores Zcash sends after the network's NU7 upgrade and keeps more secrets out of the copy message.

### Fixed

- **Zcash:** ZEC sends work again after Zcash's NU7 network upgrade (version 5 transactions), and now pay the network's standard ZIP 317 fee.
- **FluxNodes and Flux ID:** Copying a FluxNode identity key, a storage phrase or your Flux ID private key no longer shows it in the copy message.

## [8.41.0] – Security Hardening

Version 8.41.0 strengthens wallet security and improves KMD rewards, swaps, sends and Ravencoin assets.

### Added

- **Broccoli (F3B):** Broccoli on BNB Smart Chain is now supported.

### Updated

- **Security:** Stronger protection for your private keys, accounts and copied keys.
- **WalletConnect and Links:** Safer dApp connections, links and sign-in.

### Fixed

- **KMD Rewards:** Updated to the latest Komodo rewards rules.
- **Sends:** Better address and balance checks when sending.
- **Swaps:** Clearer swap messages and more reliable Fusion swaps.
- **Ravencoin Assets:** Improved Ravencoin asset sends.
- **BitcoinZ Full Node:** Improved BitcoinZ full-node support.
- Various UI/UX improvements and stability fixes
- Performance optimizations and general bug fixes

## [8.40.1] – Sell Fix

Version 8.40.1 fixes selling crypto on the Sell screen in 8.40.0.

### Fixed

- **Sell:** Max and typed amounts no longer drop to 0 for BTC and many other coins, so they can be sold again.

## [8.40.0] – Safer Swaps & Sends

Version 8.40.0 gives swaps and sends clearer results, adds Solana Token-2022 tokens and the top KRC-20 tokens, improves Ledger sends on Ethereum and other EVM chains, and moves ZelCore to its new publisher, InFlux Technologies USA LLC.

### Added

- **Solana Token-2022:** WINGS, AI16Z, BIO and other tokens on Solana's newer token program show their balance and history, and you can send, receive and merge them.
- **KRC-20 Tokens:** The top KRC-20 tokens are built in with their names. Tokens you list on a marketplace show on the token page and count toward your balance.
- **dApp Safety Checks:** ZelCore checks Cardano and Kaspa dApp requests before you approve them and warns you when it finds a risk. If a request can't be checked, you can check it again.

### Changed

- **New Publisher:** ZelCore is now published by InFlux Technologies USA LLC. Installed apps keep updating as usual. A newly downloaded Windows installer may show "Windows protected your PC" for a while.
- **macOS 13 or Later:** ZelCore now runs on Electron 44, which needs macOS 13 or later. Macs on macOS 12 stay on 8.39.
- **Hardware Wallets:** Sell is available for hardware wallets that can send the coin, and the swap screen tells you up front when a hardware wallet can't be used.
- **Portfolio:** Coins without a market price show a dash, and the total says how many it leaves out. Small amounts and low prices are shown more precisely.
- **Lighter App:** Some libraries load only when you need them, and unused code was removed.
- **Dependencies:** Routine updates for security and stability.

### Fixed

- **Swaps:** Each swap ends with one clear status: sent, not sent, or still being confirmed. Rango swaps confirm with the network before showing a result.
- **Swap Screen:** Quotes, amounts and fees follow the pair you pick, Max uses your live balance, and Rango routes show their network fee. Tron swaps through Rango need at least 40 TRX for fees.
- **Cardano Swaps:** ZelCore checks the deposit against your balance, the fee and the minimum ADA before it creates the order. Max leaves 0.01 ADA spare.
- **Fusion:** Min suggests a round amount, and legacy Fusion swaps ask for your d2FA PIN.
- **Buy and Sell:** Improvements to Max, quote refresh and order history.
- **Sends:** ZelCore checks the recipient and amount before you enter your PIN and confirms the network's answer for Tron, Bittensor and EVM sends. Improvements for Avalanche X-Chain, Veil and Polygon, and right-click paste keeps the full payment note.
- **Ledger:** Improved sends on Ethereum, Polygon, BSC and Avalanche C-Chain. ZelCore waits for your approval on the device and shows a clear message if you reject it or unplug the device. Polygon and BSC use the Ethereum app.
- **FluxDrive and Zelcore+ Payments:** Each payment is sent only once, also across a restart or an account switch. A payment that is still waiting to be credited offers **Check now** and a way to contact support.
- **Balances:** If a balance can't be loaded, ZelCore keeps the last known amount and tries again. Incoming-transaction alerts only show new payments.
- **Deleting an Account:** A running full node's wallet is encrypted before the account is deleted.
- **Fluxnodes:** The Lock and Release buttons stay in view in a narrow window.
- **Earn:** Titan APR includes the yearly 10% reduction in Flux rewards, Available to Stake leaves room for the fee, and history reloads when you switch chains.
- **Other Fixes:** Improvements to dates and app language, Tax & CSV export date ranges, XRP activation notices, WalletConnect messages, Easy Login and privacy.

## [8.39.0] – Tax Export & Kaspa

Version 8.39.0 rebuilds Tax & CSV export with complete history, fiat values and templates for popular tax tools, brings KNS names, KRC-20 token discovery, UTXO consolidation and Ledger support to Kaspa, lets you delete a FluxNode and free its collateral without a transaction, replaces the node maps with a faster built-in map, and adds InstaSwap as a swap provider.

### Added

- **Tax & CSV Export:** One export for every coin. Open it from the Export CSV button on a coin's screen or from **Tax & CSV export** in the wallet menu. Pick the wallets, coins and period, then save one combined file or one file per coin. The dialog lists every server it will contact. An encrypted cache on your device means a repeat export only reads what is new. Deleting an account clears its cache.
- **Tax Tool Templates:** Layouts for Koinly, CoinTracker, CoinLedger, CoinTracking, Blockpit, ZenLedger, TokenTax and eleven more tools, plus neutral and accountant layouts. Each follows the tool's published sample file. Save as CSV, XLSX or JSON. The ZelCore classic and Koinly layouts are free for everyone.
- **Custom Mappings and Address List:** Add, reorder and rename columns, map each to a field or a fixed value, and set the date format, timezone, decimal separator and sign convention. A preview shows your own history. Mappings can be exported and imported. For tax tools that sync by address, you can also export or copy a list of your public addresses. It never contains keys.
- **Zelcore+ for Tax Export:** The tax tool layouts other than ZelCore classic and Koinly, fiat values, and creating, editing or importing custom mappings come with Zelcore+. Mappings you already saved can always be exported or deleted, with or without Zelcore+.
- **Kaspa Names:** Send KAS or KRC-20 tokens to a KNS name such as `alice.kas`. The resolved address is shown under the name, and Send stays disabled until it resolves.
- **KRC-20 Tokens:** Tokens your wallet holds are listed under Imported Kaspa Tokens in Add Assets. They are not added to your portfolio on their own, because anyone can send a token to any address. Verify shows a token's logo, decimals, supply and minting state before you import it, and refuses a ticker that was never deployed. The KAS and token screens find interrupted transfers, whose 0.3 KAS deposit was stuck, and let you complete them.
- **Kaspa Tools:** With more than 80 UTXOs, the KAS screen offers **Consolidate UTXOs** and shows the merge count and total fee before signing. **Load More** fetches older transactions. Incoming payments show within seconds while a Kaspa or KRC-20 screen is open. Sign Message works with Kaspa addresses, in the Kaspa NG and KasWare format.
- **Kaspa on Ledger:** Import a Kaspa address from a Ledger device and send KAS. KRC-20 tokens on Ledger are not supported yet.
- **KCC Tokens:** Kaspa covenant tokens (KRON and KCC-20) at your address are found, checked against ZelCore's own Kaspa node, and shown with balance, supply and history. They are view-only for now: sending is not supported yet.
- **iKAS to KAS:** The Igra bridge can move iKAS back to KAS. The iKAS is burned on Igra, and the KAS typically arrives within 48-72 hours. Limits and fees are read live from the bridge.
- **Flux on Ergo to Flux Main Chain:** In Fusion, FLUX-ERG holders at Ergo block 1,878,291 can claim 1:1 to a Flux address with the new migration option, with no fee. Existing snapshot and mining claims now pay out on the Flux main chain, to one of your Flux wallets.
- **InstaSwap:** InstaSwap is now a swap provider, in three forms: InstaSwap routes your swap through decentralized exchanges, InstaSwap Private makes the deposit and payout impossible to link on-chain, and InstaSwap ZK settles through a zero-knowledge shielded pool.
- **Swap Badges:** Swap offers can show DEX, Private and ZK badges, with a legend that explains each. A ZK swap can take more than an hour.
- **CumulusVPN:** CumulusVPN joins FluxDrive and the other Flux network apps in Apps. It opens the CumulusVPN website on desktop and the App Store or Google Play listing on mobile.

### Changed

- **Export Accuracy:** The export reads each address's history to the end, where the old export stopped after one page or a fixed number of rows on many chains. Fees are counted for the wallet that paid them. Failed transactions keep their fee and show no amount. Contract calls, internal transfers and both sides of a swap are written out. Every row is valued from full price history. Rows ZelCore cannot price or classify are flagged, never dropped and never valued at 0. Prices are only fetched when the chosen layout has fiat or price columns. Cosmos Hub, Osmosis, Cardano, Sui and BNB Beacon Chain can now be exported.
- **Export Layout:** The ZelCore classic layout has new columns, fees are rows of their own, and a transfer between your own addresses shows only its fee. Retired coins such as Fantom Opera and VeriBlock have no history source left and cannot be exported. Their coin screen says why.
- **Delete a FluxNode, Free Its Collateral:** Deleting a node used to last only until the next refresh, which locked the collateral again. Now the collateral is free at once, with no transaction, and the node stays deleted after restarts and logins. Its unspent collateral is listed under **Available to lock**, with a **Lock** button. Adding a node whose collateral is already listed points you to Edit.
- **New Node Map:** The Fluxnodes and Firo maps are rebuilt. They have no watermarks, follow the night or light theme, and zoom smoothly. Hover a location for its nodes, click a country to filter, and use **Only my nodes** to see just yours, including new nodes the network list does not show yet. The map opens at once from saved data and refreshes in the background. In narrow windows it sits under the node table.
- **Kaspa Sends:** The fee shown is the fee charged. A send with an unclear outcome is checked before the app reports it, so you are not led to pay twice. A mistyped or wrong-network address is flagged as you type. KRC-20 transfers pause while the Kasplex indexer is down, as Kasplex asked of all wallets, and resume when it is back.
- **Hardware Wallets:** Hardware Wallet appears in the import menu without the Experimental label. Trezor still needs experimental features turned on. Swap, Sell, Earn, WalletConnect, Sign Message and other actions a hardware wallet cannot sign are hidden or refused with a clear message, instead of failing part-way or creating an exchange order first.
- **Lighter Startup:** ZelCore loads less than half as much code at launch. Code for Veil, Polkadot, Monero, Cardano and Ergo loads the first time you use those chains.
- **Translations:** All 18 languages cover every screen again. About 27,000 missing translations were added and about 5,000 existing ones corrected.

### Fixed

- **Ledger Sends:** Since 8.38.0, every Ledger send showed "Unknown error" while the device was still waiting for your approval, and a Ledger could get stuck on "Loading device…". Sends now wait for the device, and the wizard notices an app you open on the device later.
- **PIN Before Swapping:** Swap Now and the Fusion deposit ask for your d2FA PIN before signing, like Send, if d2FA is enabled.
- **Cardano Token Sends:** A token send from a wallet holding other tokens could be refused by the network, and leftover tokens could be left out. The minimum ADA is now priced at the current network rate, and leftover tokens come back as change. Max ADA from a wallet that holds tokens was refused by the network. It now works, and the send stops if the amount changed after you confirmed it. When the change was below the network minimum, up to about 1 ADA could be added to the fee. The send now draws on more of your balance, so that change comes back to you instead. Amounts with more decimal places than a token allows are refused.
- **Kaspa Sends:** A send that would leave a small change, about 0.15 to 0.4 KAS, was refused with "change too small". It now goes through. Max on a KRC-20 token sends the whole token balance.
- **Kaspa History:** Transactions the network never accepted showed as successful. They now show as pending or failed. KRC-20 token screens, which showed an empty history, now list transfers, mints and marketplace trades. The KAS balance updates right after a KRC-20 send. After switching accounts, the next account no longer sees the previous account's Kasplex indexer warning or KCC token status.
- **Igra Bridge:** An amount equal to your whole KAS balance was accepted, and the bridge then failed with a generic error, because the entry pays its fee on top. The bridge now shows the network fee, and Max sends your balance minus that fee.
- **Deleting an Account:** Deleting an account while a full node was running only logged you out, and the account stayed. It is now deleted once the node stops. If the node cannot be stopped, the account is kept and an error is shown.
- **Polkadot, Kusama and Beldex:** Polkadot and Kusama history failed to load with "Error while obtaining Polkadot transactions". It loads again, and no error is shown right after a Polkadot send. OpenAlias names that point to a Beldex integrated address or subaddress were refused. They now validate.
- **Payments and Saving:** Starting a second payment while the "Transaction Sent!" window was open left an empty send form. It now fills the form. A change made within 10 seconds of an earlier save, for example when you closed the app right after it, could be lost. It is now saved.
- **Ergo and Flux on Ergo:** A private key that did not match the Ergo address got past step two of a claim and failed on send. It is now refused at step two. Closing the app while an Ergo token consolidation was waiting could make the app offer a second one, which the network rejects. The pending consolidation is now remembered.
- **FluxDrive Payments:** Reopening the plans window after paying could start a new payment and strand the first. A payment sent in the last 2 hours is now picked up again, and the window waits for it to be credited. A server error after a payment was sent no longer brings the Pay button back, since the first payment may already be on its way.
- **Node Map Filters:** The tier filter on the Fluxnodes map did not work, your own nodes were missed when their saved IP had no port, and nodes without a known location were drawn in the Gulf of Guinea.
- **Earn, Switches and Dropdowns:** The positions table Actions column stays visible on narrow screens, so unstake, withdraw and redeem can be reached. Some switches, such as those in Earn, had a second knob drawn over them. In the night theme, text behind an open dropdown list showed through it.
- **Horizen:** The ZEN balance and history no longer loaded, because the old ZEN explorers now show the Base network. They load again from Horizen's legacy explorer. Horizen's mainchain stopped at block 1,807,300 when ZEN moved to Base, so Send is now disabled for mainchain ZEN. ZEN on Base is listed as Horizen BASE Token.
- Various UI/UX improvements and stability fixes
- Performance optimizations and general bug fixes

## [8.38.0] – Security Screening & XDC Network

Version 8.38.0 screens the addresses, tokens and dApps you interact with against known scam and drainer lists, adds XDC Network as a fully supported blockchain, protects your Ergo tokens from storage rent, and brings 142 new tokens across nine chains.

### Added

- **Scam & Drainer Screening:** Before you send, swap or approve a WalletConnect request, ZelCore now checks the recipient, token spender and dApp against known scam and drainer lists and warns you in red. Known scams need an explicit confirmation before signing. Turn it off any time under Settings > Security.
- **Spam Token Filter:** Turn on Hide spam tokens under Settings > Security to keep tokens flagged as honeypots, fakes or airdrop scams out of your portfolio. It is off by default. Nothing is deleted; find hidden tokens under Asset Management and show any you actually want.
- **XDC Network:** XDC is now a fully supported blockchain — balances, transaction history, sending, receiving and CSV export. USDC and Wrapped XDC ship with it, and any other XDC token can be added by its contract address.
- **XDC Addresses in Either Form:** Addresses written the `xdc…` way are accepted wherever XDC or an XDC token is sent, and when importing an XDC token. Pasted into another network's send screen, an `xdc…` address is refused with a note saying which network it belongs to, so funds never land on the wrong chain. The Receive screen shows both the `0x…` and `xdc…` spelling of your address, each with its own copy button.
- **Ergo Tokens at Risk Alert:** On Ergo, a box that sits unmoved for four years with too little ERG can be claimed by anyone, without your private key, tokens included. Right after you log in, ZelCore checks the Ergo address of every wallet with Ergo activated. If any of your Ergo token boxes will become claimable within a year, a dialog lists each affected wallet with its tokens and the date, and offers **Secure my tokens**: a self-transfer that moves them into a single box carrying enough ERG to survive storage rent for decades. The alert returns at every login until the tokens are secured, and the Ergo send screen links to it while a wallet is at risk.
- **Ergo Storage Rent Explained:** The send screen of every Ergo asset explains the four-year rule in plain words, with a link to the announcement.
- **142 New Tokens:** We added 142 popular tokens on Ethereum, BNB Smart Chain, Base, Arbitrum, Optimism, Solana, TON, Sui and Cardano, so more of what you can swap is also something you can hold.

### Changed

- **1 ERG on Every Ergo Token Transfer:** Sending an Ergo token now attaches 1 ERG to the recipient's box instead of the 0.001 ERG network minimum, giving the box decades of rent coverage. Sending a token needs at least 1 ERG plus the fee in your wallet. Swaps and Fusion deposits keep the 0.001 ERG minimum, since the provider sweeps the deposit and would keep the extra ERG.
- **Flux on Ergo Discontinued:** The Flux–Ergo bridge is terminated. FLUX-ERG balances at Ergo block 1,878,291 (September 21, 2026) are honored 1:1 and can be claimed inside Fusion from early October. Do not buy FLUX on Ergo.

### Fixed

- **Solana Staking Minimum:** Solana raised the minimum for a new stake account to 1 SOL. The Earn wizard still accepted smaller amounts and the stake then failed at the last step with a raw error code. It now asks for at least 1.0023 SOL up front, and the confirmation step shows the validator your stake actually goes to.
- **Flux Earn Redeem:** When a Titan stake expired, the Redeem window left out the returned stake and could block the redeem entirely. It now shows and pays out the full amount, stake included.
- **Stable Assets List:** Seventeen stablecoins the app already ships were missing from the Stable Assets group — USDC on BNB Smart Chain and USDT on Arbitrum and Optimism among them. The group is complete again.
- **Token Balance Errors:** On chains that read tokens one at a time, an unreachable node left the old token balances on screen with nothing to say they were stale. That now reports as the error it is.
- Various UI/UX improvements and stability fixes
- Performance optimizations and general bug fixes

## [8.37.1] – Buy & Sell Sign-In Fix

Version 8.37.1 fixes Buy & Sell provider checkouts that could not sign you in on desktop 8.37.0.

### Fixed

- **Buy & Sell Sign-In:** Third-party provider checkouts opened from the Buy and Sell screens could fail to load or sign you in on desktop. Providers' pages and sign-in popups now receive the request headers they expect.

## [8.37.0] – Tokenized Stocks (bStocks)

Version 8.37.0 introduces bStocks — tokenized US stocks on BNB Smart Chain, backed 1:1 by real shares — and lets you buy FluxDrive storage plans with FLUX without leaving the app.

### Added

- **bStocks — Tokenized US Stocks:** Browse and add tokenized US equities on BNB Smart Chain from a dedicated "Add bStocks" screen. Each bStock is backed 1:1 by real shares, issued by BTech Holdings Ltd under an FSRA-approved prospectus (ADGM). A one-time introduction explains how they work the first time you sign in.
- **bStock Prices & Charts:** Every bStock shows a live price and full price-history chart in your portfolio, along with how many shares each token represents.
- **Buy & Sell bStocks:** bStocks are available in the Swap and Buy/Sell screens, so you can trade into and out of them using the balances you already hold.
- **FluxDrive Plans In-App:** Buy or renew a FluxDrive storage plan with FLUX without leaving ZelCore. The plan is credited to the FluxID of the wallet you pay from, and you are notified as soon as it lands.

### Updated

- **Earn PIN Confirmation:** Staking actions in the Earn tab — stake, unstake, modify and redeem — now ask for your d2FA PIN before signing, the same as sending. Accounts without d2FA enabled are unaffected.
- **FluxDrive Search:** File search now looks across your whole FluxDrive account instead of only the files already loaded on screen.
- **Longer Price Charts:** The 3-month, 1-year and max chart ranges now show the year on date labels, so points months apart are no longer ambiguous.

### Fixed

- **Flux Staking Sign-In:** Fixed FluxID sign-in failing for anyone using a region proxy. Sign-in now connects directly and only falls back to the proxy when the direct connection is blocked, so the login phrase is always verified by the server that issued it.
- **Titan Staking:** The redeem dialog now lists labeled wallets instead of a raw internal ID, completed stakes are tagged correctly, and the MAX button no longer fills in a negative amount when the network is fully subscribed.
- **Portfolio Stability:** Fixed the app breaking when opening or switching to a coin whose data is temporarily unavailable.
- **FluxDrive Messages:** An expired-subscription notice no longer shows raw page code in the notification, and it is now recognized whatever wording the server returns.
- Various UI/UX improvements and stability fixes
- Performance optimizations and general bug fixes

## [8.36.0] – SUI Network Migration

Version 8.36.0 reconnects SUI after the Sui network switched off the interface ZelCore relied on.

### Fixed

- **SUI Restored:** The Sui network retired the connection method ZelCore used, which left every SUI action failing — balances, transaction history, sending, swaps, staking and connected apps. SUI works normally again, and now falls back to another connection if one is unavailable.
- **SUI Staking:** Rewards and APY are worked out from each validator's own on-chain rate history, and every stake position now shows the validator actually holding it.
- Various UI/UX improvements and stability fixes
- Performance optimizations and general bug fixes

## [8.35.2] – NEAR & SUI Staking

Version 8.35.2 fixes ZelCore+ purchases failing at checkout, adds a total-rewards view for NEAR staking, and tidies up notifications and dialogs.

### Updated

- **NEAR Staking Rewards:** The Earn tab now shows the total rewards you've earned from NEAR staking, worked out from your complete staking activity — stakes, unstakes, and withdrawals.

### Fixed

- **ZelCore+ Purchases:** Fixed purchasing ZelCore+ failing with an error after checkout. Longer plans and certain regional number formats were affected regardless of balance; purchases now go through, and if your wallet doesn't hold enough FLUX you get a clear message instead of an error.
- **Notifications & Dialogs:** Incoming-transaction popups no longer pile up — at most three show at once and they dismiss sooner. Long notification messages now wrap instead of being cut off, and popup dialogs scroll properly when their content is taller than the window.
- **SUI Staking History:** Failed transactions in the SUI staking history are labeled correctly again.
- Various UI/UX improvements and stability fixes
- Performance optimizations and general bug fixes

## [8.35.1] – NEAR & SUI Staking

Version 8.35.1 restores Zcash (ZEC) sending after the network's NU6.3 upgrade and fixes Zcash balances not displaying.

### Fixed

- **Zcash Sending:** Updated the transaction library for Zcash's NU6.3 network upgrade, so ZEC sends are signed with the correct consensus branch ID and accepted by the network.
- **Zcash Balances:** Fixed Zcash balances and transaction history not displaying after a backend explorer upgrade.

## [8.35.0] – NEAR & SUI Staking

Version 8.35.0 adds staking for NEAR and SUI in the Earn tab, makes prices far more reliable on restrictive networks, and hardens the Send screen and transaction history across many coins.

### Added

- **NEAR Staking:** Stake NEAR to earn rewards directly in the Earn tab — pick a validator, stake, unstake fully or partially, and withdraw when you're ready, with live APY (after commission) and full staking history.
- **SUI Staking:** Stake SUI to earn rewards in the Earn tab, with a clear heads-up during the activation period before rewards begin, plus network info and staking history.

### Updated

- **Dependencies:** Routine same-major dependency updates across the app for security and stability.

### Fixed

- **Prices on Restrictive Networks:** Fixed prices and values not loading for some users behind proxies or restrictive networks. ZelCore now falls back to a direct connection when the proxy is blocked, retries automatically, remembers your last rates at startup, and shows a banner if prices look out of date.
- **Send Screen Reliability:** A broad set of fixes so the Send screen shows accurate fees and clear error messages across NEAR, SUI, TON, XRP, Cardano, Kaspa, Algorand, and EOS — no more stuck spinners, blank or zero fees, or silently swallowed errors.
- **"Transaction Sent" Popup:** Fixed a case where the confirmation popup could linger or reappear after switching coins.
- **FIO Crypto Handles:** Fixed address resolution so sending to FIO Handles works reliably.
- **Igra Bridge:** Restored bridging on the Igra network following its Toccata upgrade.
- **Transaction History:** More reliable history loading for Cosmos-based coins and Ink.
- Various UI/UX improvements and stability fixes
- Performance optimizations and general bug fixes

## [8.34.0] – Kaspa Fees & Swap Improvements

Version 8.34.0 fixes Kaspa (KAS) sending and swaps, improves swaps, smooths out token importing, and adds Wings (WINGS) on Solana.

### Added

- **WINGS on Solana:** Wings (WINGS) is now built in on Solana, so its price shows up automatically, with no manual import needed. This brings the total to 736 supported coins. (Correction: WINGS balances only show from 8.40.0, which adds support for Solana Token-2022 tokens.)

### Updated

- **Token Import:** Importing a token ZelCore already supports now just adds it to your portfolio, instead of showing a confusing error. This covers all token-import screens.
- **Swaps:** Quotes are fetched more efficiently, so the app no longer sends repeated requests for amounts you've already changed.

### Fixed

- **Kaspa (KAS) Sending & Swaps:** KAS sends and swaps were being rejected by the network over fees. They now use a live fee estimate and go through reliably, and the Send screen shows the estimated fee before you send.
- **Swap & Buy/Sell History:** Fixed a background refresh issue in the swap and Buy/Sell history screens that could keep running after you left them.

## [8.33.0] – Hyperliquid HyperEVM

Version 8.33.0 brings full Hyperliquid HyperEVM support to ZelCore — the native HYPE coin alongside the WHYPE, PURR, USDC, and USDT0 tokens — with WalletConnect and FIO Crypto Handle support.

### Added

- **Hyperliquid HyperEVM:** Added support for the Hyperliquid HyperEVM network (chain 999) and its native **HYPE** coin, including send, receive, and balance/transaction history. This brings the total to 98 supported blockchains.
- **HyperEVM Tokens:** Added the **WHYPE**, **PURR**, **USDC**, and **USDT0** tokens on Hyperliquid HyperEVM.
- **WalletConnect & FIO:** Hyperliquid HyperEVM (`eip155:999`) is now recognized over WalletConnect and supported by FIO Crypto Handles.

### Fixed

- **BitcoinZ Sending:** Updated the transaction library for BitcoinZ's Canopy hard fork, so BTCZ sends are signed with the correct consensus branch ID and accepted by the network.
- **Buy/Sell History:** The transaction-details popup on the Buy and Sell crypto screens now displays its content left-aligned even when opened directly, without first visiting the Swap screen.

## [8.32.1] – Maintenance

### Updated

- **Dependencies:** Routine same-major dependency updates for security and stability, including Vue, ethers, axios, and DOMPurify.

### Fixed

- **Zcash Sending:** Updated the transaction library for Zcash's NU6.2 hard fork, so ZEC sends are signed with the correct consensus branch ID and accepted by the network.

## [8.32.0] – Performance & Polish

Version 8.32.0 modernizes ZelCore's interface foundation for a more stable, maintainable wallet, alongside larger FluxDrive uploads and smarter Buy/Sell crypto search.

### Added

- **FluxDrive Larger Uploads:** The maximum file upload size has been raised from 100 MB to 5 GB:
  - Limit is now read live from the FluxDrive service, with a 5 GB bundled fallback
  - The upload dialog shows the current cap (e.g. "5 GB")

### Updated

- **Performance & Stability:** Roughly 112 of the app's screens, panels, and dialogs — including Send, Receive, Portfolio, Login, Account, Welcome, Fusion, FluxDrive, Buy, and Sell — have been rebuilt on Vue 3's modern architecture. This is an internal modernization for a more maintainable, up-to-date foundation; the wallet looks and works exactly as before.
- **Buy/Sell Crypto Search:** The asset pickers on the Buy and Sell crypto screens now match by ticker symbol (e.g. "BTC") and coin name (e.g. "Bitcoin"), not just the internal coin ID.
- **Titan Staking:** The Titan stake modify dialog now shows estimated APY per lockup period instead of the raw fee percentage, matching the rest of the Earn flow.
- **FluxDrive Service:** Migrated to new FluxDrive backend and IPFS gateway endpoints for continued uploads, downloads, and previews.

### Fixed

- **Sell Crypto Balance:** Fixed the available (spendable) balance shown on the Sell crypto screen for XRP, XLM, Polkadot, and Flux, which previously failed to calculate.
- **FluxDrive Large Uploads:** Raised the client upload timeout so large, multi-gigabyte transfers no longer abort partway through.
- Various UI/UX improvements and stability fixes
- Performance optimizations and general bug fixes

## [8.31.0] – Maintenance & Polish

### Fixed

- **Swap Provider Ranking:** Providers are now sorted by output amount, so the `BEST RATE` badge reflects the actual best deal. Provider cards also display the effective rate (buy/sell) consistent with the output column.
- **Purchases:** Fixed the Finchpay logo by URL-encoding `#` characters in the asset URL.

### Updated

- **Clipboard:** Clipboard access has been refactored to go through the Electron main process, removing the deprecated renderer-side dependency.

## [8.30.1] – Bug Fixes & Solana NFT Improvements

### Fixed

- **Solana NFT Transfers:** Rewrote NFT transfer logic using Metaplex Umi and DAS API. Now supports standard, programmable, compressed, and Metaplex Core NFTs.
- **Avalanche C-Chain:** Fixed transaction fetching and display.

## [8.30.0] – Igra L2 Mainnet & KAS Bridge

Version 8.30.0 brings full Igra L2 mainnet support to ZelCore, including a native KAS-to-iKAS bridge and access to the ZAP fair-launch auction platform.

### Added

- **Igra L2 Mainnet (iKAS):** Full integration of the Igra L2 blockchain (chain ID 38833), an EVM-compatible Layer 2 built on Kaspa:
  - Native iKAS coin with send/receive
  - IGRA governance token support
  - WalletConnect support for Igra dApps
  - News feed integration via Igra Labs official channels

- **Igra Bridge:** In-app bridge dialog for transferring KAS (Kaspa L1) to iKAS (Igra L2):
  - One-click bridging with live balance and fiat estimates
  - Minimum bridge amount of 10 KAS
  - Accessible from Kaspa and Igra coin screens

- **ZAP Auction Portal:** Access the Zealous Auctions Protocol (ZAP) fair-launch DEX directly from ZelCore:
  - Connect to ZAP via WalletConnect from the Igra coin screen
  - Every transaction requires explicit approval inside ZelCore

### Updated
- **Dependencies:** Updated electron-builder, WalletConnect, Polkadot, Stellar, Solana, Cardano, Alephium, and other core libraries
- **Igra Testnet:** Renamed to "Kaspa (Igra Testnet)" with distinct branding to differentiate from mainnet

### Fixed

- Various UI/UX improvements, linter fixes, and stability improvements
- CSV export fixes for Stellar and Solana

## [8.29.0] – Earn: Multi-Chain Staking

Version 8.29.0 introduces Earn, a new multi-chain staking feature that lets you stake and earn rewards directly from ZelCore across Solana, Ethereum, and Flux (Titan) blockchains.

### Added

- **Earn – Multi-Chain Staking:** Stake assets and earn rewards without leaving your wallet:
  - **Solana Staking:** Delegate SOL to earn staking rewards, powered by Chorus One validator infrastructure
  - **Ethereum Vault Staking:** Stake ETH through Chorus One vault for competitive APY
  - **Flux Titan Shared Nodes:** Participate in Flux Titan shared node staking with tiered lockup options (3, 6, or 12 months)

- **Earn Quick Actions:** Stake button added to Portfolio and Coin Overview screens for quick access to staking

- **Staking Provider Partnership:** Chorus One integrated as staking infrastructure provider for Solana and Ethereum

### Fixed

- Various UI/UX improvements and stability fixes

## [8.28.0] – Rango DEX Integration

Version 8.28.0 introduces Rango DEX swap support with client-side signing across multiple blockchains.

### Added

- **Rango DEX Swap Support:** Swap tokens across multiple blockchains directly from your wallet, supporting EVM chains, Solana, Tron, Cosmos, TON, NEAR, Sui, and Kadena

### Updated

- **Swap Experience:** Added loading spinner overlay during swap execution, dynamic status labels in swap history, and new swap progress notifications (swap sent, executing swap, approving token)
- **Native Token Addresses:** Corrected contract addresses for Base, Arbitrum, and Ink chains to use the canonical native token address

### Fixed

- **Transaction Search:** Added safety guards to prevent crashes when accessing undefined transaction data
- **Swap History Fees:** Fixed fee calculation to properly handle missing fee values

## [8.27.0] – Address Generation Engine & Osmosis Integration

Version 8.27.0 introduces a brand-new address generation engine supporting 30+ blockchain families, adds Osmosis blockchain support, and brings performance improvements across the application.

### Added

- **Address Generation Engine:** Completely new address derivation system covering all supported blockchain families:
  - Unified BIP44 derivation logic with per-family address generators
  - Support for Bitcoin variants (Legacy, SegWit, Native SegWit, Taproot), Ethereum-like chains, Cosmos-based chains, Solana, Cardano, TON, Tron, Substrate/Polkadot, Stellar, XRP, Algorand, Near, Sui, Kadena, Alephium, Ergo, Neo, Ontology, Veriblock, Veil, Kaspa, BNB, Avalanche, EOS, FIO, and more
  - Encrypted address caching for faster wallet loading
  - Automatic cache regeneration on version mismatch

- **Osmosis (OSMO) Blockchain Support:** Full Cosmos-based chain integration including:
  - Native OSMO coin with send/receive
  - USDC token support

- **FluxNodes Collateral Public Key:** Node operators can now view the collateral public key directly in the node dashboard and edit dialogs

- **XRP Transaction History:** Expanded transaction history to include non-payment transaction types

### Updated

- **Application Performance:** Optimized build with improved code splitting for faster load times (vendor-vue, vendor-element-plus, vendor-blockchain, charts)
- **Encryption Layer:** Refactored to use Web Crypto Subtle API with compression support for improved performance
- **CSV Export:** Improved portfolio CSV export with enhanced data handling
- **Veil Packages:** Updated Veil dependencies and adjusted patches

## [8.26.0] – Cardano Enhancement & Kaspa Improvements

Version 8.26.0 expands Cardano capabilities with native token support and WalletConnect integration, while introducing Kaspa transaction optimizations and performance enhancements.

### Added

- **Cardano Token Support:** Full native token support for the Cardano blockchain:
  - SNEK (Snek) token support
  - MIN (Minswap) token support
  - WMT (World Mobile Token) support
  - Manual Cardano token import functionality

- **Cardano WalletConnect Integration:** Complete WalletConnect support for Cardano enabling:
  - Seamless connection to Cardano dApps
  - Transaction signing through WalletConnect
  - Support for CIP-30 wallet standard

### Updated

- **Kaspa Transaction Handling:** Improved UTXO management and transaction processing:
  - Minimum transfer threshold set to 0.3 KAS for change outputs
  - Optimized UTXO selection for better transaction efficiency
  - Enhanced fee calculation and change handling

## [8.25.0] – Cosmos Integration & Expanded Token Support

Version 8.25.0 brings full Cosmos (ATOM) blockchain integration and expands the CLORE ecosystem with ETH token support.

### Added

- **Cosmos Hub Blockchain Support:** Full integration including:
  - Native ATOM coin with send/receive
  - USDC token support
  - WalletConnect for Cosmos dApps
  - Manual IBC token import
  - Transaction history
  - News feed integration

- **CLORE Ecosystem Expansion:** Added ETH token support on the CLORE blockchain network

### Updated

- **FluxNodes Dashboard:** Enhanced node management with new "Start All Nodes" functionality and improved individual node start dialogs

### Fixed

- **Kadena SpireKey Accounts:** Implemented sending to SpireKey (`r:`) accounts with clear user messaging
- **Veil Sending:** Enhanced transaction building with proper UTXO handling and zerocoin conversion detection

## **[8.24.2] – User Interface Improvements**

### **Added**
- **Quick Receive Button:** New receive button in portfolio for easy QR code and address access
- **Message Signing:** Now available to all users (previously ZelCore+ only)

### **Updated**
- **Wallet Editing:** Added edit icon to portfolio for easier wallet management
- **Experience:** Improved dropdown navigation

## **[8.24.1] – Maintenance Release**

### **Fixed**
- **Veil Performance:** Optimized WASM module loading for faster address generation
- **ETH Token Fees:** Fixed native coin balance check for gas fees on ERC-20 and other ETH-like tokens
- **Login Spinner:** Fixed spinner state during D2FA authentication flow

## **[8.24.0] – Veil Integration & Enhanced Security**

Version 8.24.0 introduces full support for the Veil privacy blockchain and important bug fixes across multiple blockchains.

### **Added**

- **Veil Blockchain Support:** Complete integration of the Veil privacy-focused blockchain:
  - Native VEIL coin support with full send/receive functionality
  - Privacy-preserving transaction capabilities
  - Dedicated Veil API and explorer integration
  - Support for viewing spend and view keys (public/secret)

### **Updated**
- **Beldex Library:** Updated to v2.0.0 to support the latest Beldex network fork
- **Login Experience:** Improved login sections with refactored token import and notification triggers
- **Platform Notifications:** Enhanced mobile-friendly notification display
- **Solana Logo:** Updated to new official branding
- **Terra Configuration:** Adjusted Terra blockchain settings

### **Fixed**
- **Monero Transactions:** Fixed patch issue affecting Monero transaction processing
- **Fusion Algorand Claiming:** Resolved issue with claiming rewards using Algorand addresses
- **Transaction Fee Validation:** Added fee checks before sending to prevent failed transactions

# **[8.23.1] – Sonic Blockchain & Enhanced Payment Features**

Version 8.23.1 introduces important bug fixes and stability improvements to enhance the user experience.

### **Fixed**
- Fetching swwap pairs properly.

## **[8.23.0] – Sonic Blockchain & Enhanced Payment Features**

Version 8.23.0 introduces Sonic blockchain support, payment callback functionality for merchants, Zcash TEX address support, and important infrastructure updates.

### **Added**

- **Sonic Blockchain Support (EVM):** Complete integration of the Sonic blockchain with the following features:
  - Native S coin support with full send/receive functionality
  - USDC, USDT, and wS (Wrapped Sonic) token support
  - WalletConnect integration for Sonic dApps and services
  - Etherscan-compatible API integration

- **Payment Callback System:** New merchant-focused feature enabling real-time payment confirmations:
  - Callback URLs can be included in payment URIs
  - Automatic POST notification after successful transactions with transaction details (ID, addresses, amount, coin)
  - Supports HTTP/HTTPS protocols with 10-second timeout
  - Compatible with all supported blockchain types

- **Zcash TEX Address Support:** Added support for Bech32m-encoded transparent addresses (ZIP-320 standard):
  - Full TEX address validation and conversion
  - Backward compatible with legacy t-addresses
  - Enhanced address flexibility for Zcash transactions

- **Global Transaction History:** New wallet-level transaction view showing recent activity:
  - Displays 20 most recent transactions across all assets
  - Includes blockchain icon overlays and coin name display
  - Refresh button for manual updates
  - Wallet label display in transaction details

- **Login Experience Improvements:**
  - New MainLogin screen with improved user interface
  - Enhanced EasyLogin workflow as default entry point
  - Legacy login option with clear visual indicators

### **Updated**

- **Kadena Explorer URLs:** Updated to use community-maintained explorers:
  - Mainnet: `explorer.kda.zelcore.io`
  - Testnet/Devnet: `explorer.chainweb-community.org`

- **Full Node Binaries:** Updated daemon versions for improved stability and performance
- **Package Dependencies:** Updated multiple core dependencies for security and performance

### **Fixed**

- Enhanced authentication flow with better error handling
- Various UI/UX improvements and stability fixes

## **[8.22.2] – Maintenance Release**

### **Fixed**
- **Substrate Chains**: Fixed transaction handling for Polkadot (DOT), Kusama (KSM), and Westend (WND) to use node-based nonce and header calls for improved reliability. Additionally these assets are now switched to assethub equivalents.

## **[8.22.1] – Maintenance Release**

### **Updated**
- **Full Node Binaries**: Updated Flux daemon to v9.0.5 for improved stability.
- **News Sources**: Updated social media news source endpoints.

### **Fixed**
- Minor coin configuration fixes.

## **[8.22.0] – Flux 9 & Notifications System**

Version 8.22.0 enhances security with a comprehensive login notification system, adds file encryption to FluxDrive, improves FluxAI navigation with an app selector, and latest flux v9.0.0 daemon.

### **Added**

- **Security Notifications System** (Opt-in required - disabled by default)
  - Users must **accept and enable** login notification tracking in the new **Notifications** section under Account settings for the feature to work.
  - **Login Activity Tracking**: View detailed history of all login attempts (successful and failed) with timestamps, device information, and location data.
  - **Known Devices Management**: Authorize and manage trusted devices for your account with device naming and removal capabilities.
  - **Security Alerts**: Receive notifications for login attempts from known, new or unknown devices.
  - **Legacy Login Warning Banner**: Visual indicator when using legacy authentication methods.
- **FluxDrive File Encryption**
  - **Encryption Toggle**: Choose to encrypt or upload files without encryption based on your needs.
  - **Visual Encryption Indicator**: Lock icon displays on files to show encryption status at a glance.
- **FluxAI App Selector**: New app selector in the topbar allows seamless switching between **FluxGPT** (chat) and **FluxONE** (image generation).

### **Updated**
- **Full Node Binaries**: Updated Flux daemon to v9.0.0 for macOS with improved performance and stability.
- **Backend Infrastructure**: Updated EVM backend for enhanced reliability across BSC, Polygon, Avalanche C-Chain, Base, Base Sepolia, Arbitrum, Optimism, Blast, and zkSync networks.

### **Fixed**
- Removed desktop spellcheck to improve performance; spellcheck remains available via context menu where needed.
- Improved FluxDrive max file size consistency and validation.

## **[8.21.0] – Kasplex Mainnet & FluxONE**

Version 8.21.0 brings Kasplex **mainnet** online, introduces **FluxONE**—our AI image studio inside FluxAI—and adds quality‑of‑life upgrades across swaps, widgets, and FluxDrive.

### **Added**

- **Kasplex Mainnet (EVM)**
  - New **Kasplex** network available in Networks (EVM‑compatible).
  - **WKAS (Wrapped Kaspa)** token support on Kasplex mainnet.
  - You can now **import Kasplex tokens**; dedicated sections added for Kasplex Testnet as well.
  - Note: **KAS on Kasplex mainnet is required for gas** when interacting with Kasplex contracts.

- **IgraLabs Testnet (EVM)**
  - Token import flow and chain indicator support included.
  - Note: **KAS on IgraLabs Testnet is required for gas** on IgraLabs Testnet contracts.

- **FluxONE (inside FluxAI) – AI Image Studio**
  - Create images with adjustable **aspect ratios**, **formats (JPG/PNG/WEBP)**, and **quality** controls.
  - **Big preview**, **one‑click download**, and **mobile share** support.
  - **Session management**: see interaction history, resume, and manage sessions.
  - **Login‑less access**: FluxONE can be launched without signing in (see EasyLogin screen).
  - **Model selection via Zelcore API** provider (e.g., *Llama 3.1, DeepSeek 8B, DeepSeek 32B*).
  - New **App Selector** inside FluxAI lets you switch between **FluxGPT** (chat) and **FluxONE** (images).

- **Quick‑access widgets**
  - New **FluxAI Shortcut** and **FluxDrive Shortcut** widgets on Portfolio, for faster access to chat, image generation, and file storage.

### **Updated**

- **Swap History:** Each swap now displays the **fiat value at the time of execution** with a helpful tooltip in history and details.
- **FluxDrive:** Clearer **max file size** display (now shown in MB) and minor upload UX polish.
- **Dependency freeze** for reproducible builds
- **Linux (.deb) installer improvements**: Sets up the `zelcore` alternative and configures Chromium sandbox permissions for improved stability on Debian‑based systems.
- Minor hardware‑wallet library alignment and build‑script refinements.

### **Fixed**
- Corrected naming/placement for testnet coins and minor visual issues (panel routing, colors, focus states).
- FluxDrive: fixed an issue with **max file size** formatting.
- General package and copy cleanups.

**[8.20.0] – FluxDrive Integration & Kasplex Support**

Version 8.20.0 introduces groundbreaking file management capabilities through FluxDrive integration and expands blockchain support with Kasplex Testnet, delivering enhanced functionality and user experience improvements.

### **Added**
  - **FluxDrive File Management System:** Revolutionary decentralized file storage and management capabilities:
    - Complete file upload and download functionality with drag-and-drop support
    - Advanced file type validation and size restrictions for security
    - Progress tracking for upload operations with parallel processing support
    - Secure file encryption before upload to protect user data
    - Integration with Flux ecosystem for decentralized storage solutions
    - File organization with folder management and navigation
    - Cross-platform file system access

  - **Kasplex Testnet Blockchain Support:** New testnet integration expanding Kaspa ecosystem support:
    - Native KAS coin support for testnet transactions
    - WKAS token support on the Kasplex testnet network
    - Full WalletConnect integration for dApp connectivity

### **Updated**
  - **Seed Phrase Security:** Enhanced seed phrase handling with improved validation:
    - Automatic trimming and lowercase conversion for consistency
    - Better paste handling with multi-word support

### **Fixed**
  - **User Interface Improvements:** Various enhancements for better user experience

**[8.19.2] – Sui Blockchain Integration & AI Enhancement**

### **Fixed**
  - **WalletConnect:** Updated WalletConnect to latest version.

**[8.19.1] – Sui Blockchain Integration & AI Enhancement**
Version 8.19.0 introduces major new blockchain support and AI capabilities, expanding ZelCore's functionality with cutting-edge features.

### **Updated**
  - **Etherscan Backends:** Updated to use v2 endpoints for enhanced performance and reliability.
  - **Daemon Update:** Updated Flux Mac daemon to latest version for improved performance and stability.
  - **Horizen Decommission:** Horizen is being decommissioned and will be removed in the future version.

**[8.19.0] – Sui Blockchain Integration & AI Enhancement**

Version 8.19.0 introduces major new blockchain support and AI capabilities, expanding ZelCore's functionality with cutting-edge features.

### **Added**
  - **FluxAI GPT Integration:** Revolutionary AI assistant feature powered by Flux infrastructure:
    - Interactive AI chat interface with session management
    - Persistent conversation history across sessions
    - Multi-language AI support
    - Secure data handling with encryption

  - **Sui Blockchain Support:** Complete integration of the Sui blockchain, enabling users to manage Sui assets directly within ZelCore. Features include:
    - Native SUI coin support with full send/receive functionality
    - USDC token support on the Sui network
    - Added swap support for SUI blockchain
    - WalletConnect integration for Sui dApps and services
    - Advanced blockchain framework implementation

### **Updated**
  - **Flux Daemon:** Updated to latest version for improved performance and stability
  - **Backend Infrastructure:** Enhanced middleware integration for better API performance
  - **Blockchain Framework:** Expanded framework to support new chain types and WalletConnect protocols

### **Fixed**
  - **FluxNodes Dashboard:** Resolved issues with node management and status display
  - **Transaction Processing:** Improved reliability for various blockchain transactions
  - **Out of Commission Handling:** Added proper handling for temporarily unavailable coins (Fantom, EOS)

**[8.18.1] – Powered by Flux**

### **Fixed**
  - **FluxNodes dashboard:** Fixed bug of FluxNode names disappearing in case a service is unreachable.
  - **Seed Phrase showing:** Fixes a bug of inability to show seed phrase for accounts using biometrics authentication only.

**[8.18.0] – Traditional Finance Integration & Multi-Language Support**

Version 8.18.0 brings a groundbreaking new feature that bridges traditional finance with crypto, plus comprehensive language support upgrades across the platform.

### **Added**
  - **Stocks Portfolio Integration:** Revolutionary new feature allowing users to connect and manage traditional brokerage accounts (stocks, ETFs, mutual funds) directly within ZelCore. Features include:
    - Connect multiple brokerage accounts through secure OAuth integration
    - View consolidated portfolio across all connected brokerages
    - Real-time portfolio values with allocation visualization
    - Privacy mode support for sensitive financial data
    - Available under ZelCore+ features
  - **Multi-Language Expansion:** Comprehensive AI-powered translations added for 17 languages:
    - Czech, Danish, Finnish, French, Greek, Indonesian, Italian, Norwegian, Polish, Portuguese, Russian, Serbian, Spanish, Swedish, Turkish, Ukrainian, and Chinese
  - **User Interface & Experience:** Added variant link styling with proper hover effect exclusions

### **Fixed**
  - **Extension Compatibility:** Fixed conditional checks for browser extension support
  - **Production Build:** Resolved production build issues

**[8.17.2] – Powered by Flux**

### **Fixed**
  - **FluxNodes dashboard:** Fixed bugs and undefined rewards display issues resolved.
  - **Swaps:** Hardcoded exchange limitations fixed - all exchanges and their limits are now properly available.


**[8.17.0] – EVM v2 API, Substrate Node Mode & Maintenance Updates**

Version 8.17.0 modernises Zelcore’s back-end plumbing, brings a smoother experience to Bittensor (TAO) holders, and rolls out the latest core-node binaries.

### **Added**
  - **Bittensor / TAO:** Balances are now fetched directly from a user-selectable WebSocket **nodeService** instead of the rate-limited Taostats API.
  - **Bittensor / TAO:** New helper to translate Substrate chain IDs and decimals.

### **Updated**
  - **Optimism, Sepolia & all other EVM explorers:** Migrated from legacy Etherscan URLs to **Zelcore-hosted v2** endpoints.
  - **Electrum proxy hardening:** **Bitcore (BTX)** and **Raptoreum (RTM)** proxies now tunnel through `127.0.0.1` for better isolation.
  - **Installer binaries:** (Linux / macOS / Windows hashes refreshed):

    | Coin           | Old                        | New |
    | -------------- | -------------------------- | --- |
    | Zcash          | 6.0.0 ➜ **6.2.0**         |     |
    | Horizen (zend) | 5.0.5 ➜ **5.0.6**         |     |
    | Firo (zcoind)  | 0.14.1.40 ➜ **0.14.1.41** |     |
    | Dash           | 22.0.0 ➜ **22.1.2**       |     |
    | Groestlcoin    | 28.0.0 ➜ **29.0.0**       |     |
    | DigiByte       | 7.17.3 ➜ **8.22.2**       |     |

  - **TAO workflow tweaks:** Auto-refresh for TAO balances is skipped to avoid node rate limits.
  - **TAO workflow tweaks:** Transaction fetch limit raised from 50 → 60.
  - **User Interface & Experience:** Offramp (Sell) and Purchase (Buy) history screens completely rebuilt to match the new UI.
  - **Swap dialog:** Zero-balance assets are now shown by default; search is null-safe and sorts non-zero balances first.
  - **Portfolio warnings:** Unsupported-coin notice expanded to include **Sinovate** and **VeriBlock** types.

### **Fixed**
  - **Kaspa KRC-20 import:**: corrected variable mix-up that blocked token saves.
  - **Substrate bonded balance:**: now returned as a fixed-precision string.

**[8.16.0] - New Chain Support and Expanded Features**

We're pleased to announce Version 8.16.0 of Zelcore! This update introduces support for a new blockchain, expands our token listings significantly, updates key Flux integration requirements, and adds enhanced portfolio management features.

**Added**

* **Blockchain Support:**
    * Introduced support for the **Ink Chain** (powered by Kraken), including native ETH, USDC.E token, and WalletConnect capabilities.
* **User Interface & Experience:**
    * Integrated direct links to **FluxOs, FluxDrive, FluxAI, FluxEdge, and FuxionX** within the APPs section for easier access to the Flux ecosystem.
    * Added new dialogs directly on the **Portfolio Overview** screen for Add/Hide Asset, Wallet Edit, and Smartify actions, streamlining asset management.
    * Added support link for swap, purchase and off-ramp transactions through affiliated providers.

**Updated**

* **Flux Integration:**
    * Enhanced Flux storage validation: A **Flux node alias is now required** before uploading configuration data to Flux storage.
* **User Interface & Experience:**
    * Improved portfolio management dialogs: Added a **wallet selector** to the new Add/Hide Asset, Wallet Edit, and Smartify dialogs for better control when managing multiple wallets.
* **Token Lists:**
    * Significantly expanded token support across multiple networks:
        * **Ethereum (ERC20):** Added LDO, DEXE, MOVE, JASMY, SPX, Gala, STRK, AIOZ, MORPHO, MOG, XAUt, EIGEN, PENDLE, SUPER, PYUSD, ROSE, ZRO, BLUR, PRIME, CTC, ETHFI, ATH, CVX, XCN, ID, SFP, BIO, MEME, VANA, AUTOS.
        * **BNB Chain (BEP20):** Added LDO, DEXE, AIOZ, PENDLE, ROSE, ZRO, ID, SFP, XCN.
        * **Solana (SPL):** Added LDO, PENGU, JUP, AI16Z, SPX, JTO, GIG, aixbt, GRASS, POPCAT, ROSE, MEW, ATH, PNUT, CVX, BIO, BOME.
        * **Base:** Added SPX, ZERO, MORPHO, MOG, aixbt, PENDLE, ROSE, ZRO, PRIME, XCN.
        * **Arbitrum:** Added LDO, PENDLE, ROSE, ZRO, ETHFI, ATH.
        * **Optimism:** Added PENDLE, ROSE, ZRO.
        * **Polygon (POLY):** Added SUPER, ROSE, ZRO.
        * **Avalanche C-Chain (AVAX-C):** Added ROSE, ZRO.

## [8.15.4] - Powered by Flux

### Fixed
- **UI Fixes and Adjustments:** Various Purchase and Swap UI Treatments. Other UI improvements.
- **Monero Sending Fix:** Fixed a bug related to monero cryptoasset sending.

## [8.15.3] - Powered by Flux

### Fixed
- **UI Fixes and Adjustments:** Various Fluxnodes App UI Treatments. Other UI improvements.

## [8.15.1] - Powered by Flux

### Fixed
- **Mobile GCM decryption incompatibility:** Resolved an issue where mobile GCM decryption was incompatible with the latest version of the desktop.

## [8.15.0] - Enhanced Security & Fluxnode Revamp

We are proud to release Version 8.15.0, delivering crucial updates in security, major improvements in encryption, and an entirely revamped Fluxnode Dashboard. See what's improved:

### Added
- **Advanced Encryption Standard (AES-GCM):** Updated encryption methods to AES-GCM, leveraging the latest cryptographic standards for robust protection.
- **Enhanced Key Derivation:** Significantly improved AES key derivation techniques to bolster security against brute force attacks.

### Updated
- **Fluxnode Dashboard Redesign:** Completely refactored the Fluxnode Dashboard, enhancing both backend logic and frontend user interface for improved clarity, usability, and functionality.
- **CS and ID Language Support:** Refreshed translations for Czech (CS) and Indonesian (ID) languages to enhance user experience.
- **Biometric Security Integration:** Upgraded biometric security measures by combining keystore and biometric secrets for superior authentication protection.

### Recommendations
- **Reset EasyLogin & D2FA:** Strongly encouraged to reset EasyLogin and Decentralized Two-Factor Authentication (D2FA) to fully benefit from the improved encryption and security updates.

## [8.14.0] - Powered by Flux

We are excited to introduce Version 8.14.0 of our wallet. This release delivers enhanced user interface improvements, updated blockchain token support, and strengthened security and login features.

### Added
- **Core Enhancements:**  
  - Implemented a Vuex hot update mechanism that refreshes the store seamlessly after application load.
  - Integrated automatic currency detection in the purchase module using ipapi, so that the default fiat currency is set based on the user’s location.
  - Introduced throttling constants and system time accuracy checks within the login flows to better protect against brute-force attempts.

### Updated
- **Token Lists:**  
  - **Arbitrum:** Added the **USDe** token.  
  - **Base ETH:** Expanded token list with **FDUSD**.  
  - **BNB (BSC) BEP20:** Now includes **USDe** and **FDUSD**.  
  - **Ethereum:** Token list updated to include **USDe** and **FDUSD**.  
  - **Optimism:** Added the **USDe** token.  
  - **Solana:** Expanded token list to include **VIRTUAL** and **FDUSD**.

- **User Interface & Experience:**  
  - Modernized layout components: several grid-based layouts have been converted to flex layouts with adjusted margins and spacing for enhanced responsiveness.
  - Updated error messaging and visual cues within the purchase module for better clarity when providers are unavailable.

- **Login & Security:**  
  - Revised login process in both standard and easy sign-in components:
    - Now checks for system time accuracy during blocked account scenarios.
    - Now D2FA pin is required to disable D2FA protection.

### Fixed
- **Styling & Layout Issues:**  
  - Corrected various styling inconsistencies in the Purchase and login components, ensuring a smoother and more consistent user experience.
  
- **Error Handling:**  
  - Improved handling of provider errors in the purchase flow.
  - Fixed login throttling behavior by enforcing proper lockout conditions and updating error notifications for time discrepancies.

## [8.13.0] - Powered by Flux

We are thrilled to announce Version 8.13.0 of our wallet, packed with new token additions, blockchain updates, and backend improvements. Here's what's new:

### Added
- **Solana Blockchain Tokens:** Added support for the following tokens on the Solana blockchain:
  - OFFICIAL TRUMP
  - Melania Meme
  - Dogelon Mars
  - JellfFishCoin
- **Kaspa KRC20 Token:** Introduced support for the **Baby Konan** token on the Kaspa blockchain.

### Updated
- **Avalanche Blockchain Implementation:** Enhanced the Avalanche blockchain integration for improved performance and compatibility.
- **Backend Updates:** Upgraded multiple backend packages and systems to ensure greater reliability, performance, and security.

We continue to focus on expanding functionality and delivering a seamless user experience. Stay tuned for more updates!

## [8.12.0] - Powered by Flux

We’re proud to introduce Version 8.12.0 of our wallet, focusing on extending blockchain support and enhancing user experience. Here's what’s new:

### Added
- **Telestai Blockchain and TLS Asset Support:** Full integration of the Telestai UTXO blockchain, including support for managing, sending, and receiving Telestai (TLS) assets.
- **Updated Translations:** Thanks to our community support we have updated translations for Italian and Indonesian languages

## [8.11.0] - Powered by Flux

We are excited to present Version 8.11.0 of our wallet, featuring new functionalities, critical fixes, and usability improvements. Here's what's new:

### Added
- **18-Word and 24-Word Seed Phrase Support:** Expanded seed phrase options to include 18-word and 24-word phrases for enhanced wallet security and flexibility.
- **Multiple Seed Account Support:** Removed the one seed account limit, enabling the management of multiple accounts within the wallet.
- **Legacy Account Option:** Introduced legacy account support with username/password options and BIP44 recommended accounts for streamlined account management.

### Updated
- **Account Synchronization:** Adjusted the sync account order for better organization and usability.
- **RVN Token List:** Updated the Ravencoin token list to include the latest assets.

### Fixed
- **Kadena Send Chain ID Visualization:** Resolved issues with visualizing chain IDs when sending transactions on the Kadena blockchain.
- **Kadena WalletConnect:** Fixed signing-related issues for a smoother WalletConnect experience.
- **XRP Minimum Balance:** Adjusted the minimum required XRP balance to 1.2 for compliance and functionality.
- **RVN Asset Sending:** Addressed bugs related to sending Ravencoin assets.
- **RVN Backend Improvements:** Implemented backend optimizations for improved performance and reliability.
- **Add Asset Dialog:** Fixed issues in the add asset dialog to ensure seamless asset management.

## [8.10.1] - Powered by Flux
We are excited to unveil Version 8.10.1 of our wallet, packed with exciting new features to broaden your crypto journey. Here's what's new:

### Fixed
- **Various Fixes:** Fixed kaspa sending issue on windows.

## [8.10.0] - Powered by Flux

We are excited to unveil Version 8.10.0 of our wallet, packed with exciting new features to broaden your crypto journey. Here's what's new:

### Added
- **Kaspa Blockchain Support (KRC20 Tokens):** We've expanded our support for the Kaspa blockchain, enabling management of KRC20 tokens. To kick things off, we've added two community favorites:
  - Kasper the Ghost of Kaspa
  - Nacho the 𐤊at

## [8.9.0] - Powered by Flux

We’re excited to unveil Version 8.9.0 of our wallet, packed with enhancements and new features to continue revolutionizing your crypto journey. Here's what’s new:

### Added
- **ZkSync Era Blockchain Support:** We’ve introduced support for the ZkSync Era blockchain, bringing cutting-edge scalability to your wallet. Supported tokens include:
  - ZkSync
  - USDT
  - USDC

### Fixed
- **Security Update:** Updated security configurations and packages.

## [8.8.5] - Powered by Flux

### Fixed
- **Various Fixes:** Fixed solana sending issue.

## [8.8.4] - Powered by Flux

### Fixed
- **Various Fixes:** Fixed swap sending issue for XRP and TON blockchains.

## [8.8.3] - Powered by Flux

### Fixed
- **Various Fixes:** Fixed swap native coin fee calculations and DAI price display for some networks.

## [8.8.2] - Powered by Flux

### Added
- **Three Protocol (THREE):** Introduced full support for the THREE Protocol ERC20 token.

## [8.8.1] - Powered by Flux

### Added
- **Offramp:** Improving moonpay support for selling assets for fiat.

### Fixed
- **UI:** Fixed some UI related issues that will stop automatic refresh of wallet.

## [8.8.0] - Powered by Flux

We are thrilled to announce Version 8.8.0 of our wallet, introducing groundbreaking features and enhancements that elevate your crypto experience. Here's what's new:

### Added
- **Crypto-to-Fiat Offramp:** Introducing off-ramp functionality, allowing you to seamlessly convert cryptocurrencies to fiat. This marks a new era in our wallet's capabilities. Only for supported countries.
- **NEAR Blockchain Support:** You can now manage assets on the NEAR blockchain, including:
  - USDC
  - USDT
- **WalletConnect Revamp:** We've completely overhauled WalletConnect integration to ensure a smoother experience and access to advanced features.
- **Hamster Kombat Token on TON Blockchain:** We've added support for the Hamster Kombat (HMSTR) token on the TON blockchain.

### Updated
- **UI/UX Enhancements in Purchase Section:** We've made significant improvements to the user interface and experience in the purchase section for more intuitive navigation and ease of use.

### Fixed
- **Security Update:** Updated security configurations and packages.

## [8.7.0] - Powered by Flux

Version 8.7.0 brings exciting new integrations, updates, and improvements designed to enhance your wallet’s functionality and user experience. Here’s what’s new:

### Added
- **Blast Blockchain Support:** We’ve introduced support for the Blast blockchain, allowing users to manage the following tokens:
  - Blast
  - WBTC (Wrapped Bitcoin)
  - WETH (Wrapped Ethereum)
  - USDB (USD Blast)
  
### Updated
- **Token Updates:** Ethos, Cronos, and FET Token specifications have been updated.
- **FullNode UI:** The FullNode interface has been revamped for a smoother and more intuitive user experience.
- **FullNode Binaries:** We’ve updated the binaries for several supported blockchains to enhance performance and compatibility, including:
  - Zcash
  - BitcoinZ
  - Groestlcoin

### Fixed
- **WalletConnect Enhancements:** Various improvements have been made to WalletConnect, including the ability to automatically disconnect sessions upon logging out for improved security and convenience.

## [8.6.2] - Powered by Flux (Windows Only)

### Fixed
- **Update Cert:** Updated windows signing certificate and process.

## [8.6.1] - Powered by Flux

### Fixed
- **Bug Fix:** Fixed a bug that was preventing sending transactions on polkadot and kusama networks.

## [8.6.0] - Powered by Flux

We are excited to introduce Version 8.6.0 of our wallet, packed with new features and critical fixes to further elevate your asset management experience. Here’s what’s new:

### Added
- **TON Blockchain Support:** We’ve added support for the TON blockchain, allowing users to manage the following tokens:
  - USDT
  - NOT
  - DOGS
- **WIF Token on Solana Blockchain:** Users can now manage the WIF token on the Solana blockchain directly through the wallet.
- **CSV Export Functionality (Mobile):** You can now export transaction history as CSV files in the mobile version of the app, simplifying record-keeping.
- **Extended Price Display Options:** We’ve expanded the ability to display asset prices in crypto, with the addition of SATS (Satoshis) and ETH as price display options.
- **Bittensor (TAO) Blockchain Support:** Added support for the Bittensor (TAO) blockchain, allowing users to manage TAO assets.
- **Optimism (OP) Network Support:** Optimism network is now supported, with the following tokens available:
  - OP
  - USDC.E
  - DAI
  - USDT
- **Revamped Monero Support:** We’ve introduced improved support for Monero by leveraging self-hosted infrastructure, providing more reliable transactions.

### Updated
- **CSV Output Location:** CSV files generated through the export function will now be saved directly to the user's Downloads folder for easier access.
- **Preparation for FLUX-BASE Snapshot:** We’ve laid the groundwork for the upcoming FLUX-BASE snapshot. Full functionality will become available in a future release, as announced.
- **Packages:** Various packages have been updated to improve security and performance.
- **Matic Renamed to POL:** The Matic network has been rebranded to POL, and the wallet reflects this update across all features.

### Fixed
- **Security Update:** Updated security configurations and packages.
- **WalletConnect QR Scanning (Mobile):** Fixed an issue that was preventing proper QR scanning of WalletConnect on mobile devices.

## [8.5.0] - Powered by Flux

We are thrilled to announce Version 8.5 of our wallet, bringing you new features and important fixes to enhance your experience and broaden your asset management capabilities. Here’s what’s new:

### Added
- **Alephium Blockchain Support:** We have added native support for the Alephium blockchain, allowing users to manage and transact with Alephium coin directly within the wallet.
- **Fantom Blockchain Support:** Users can now manage assets on the Fantom blockchain, with support for the following tokens:
  - USDC
  - USDC.E
  - DAI
- **New Tokens:** We've expanded our token support with the addition of the following tokens:
  - Bonk ERC20
  - Render ERC20
  - Brett BASE
- **UI Chain Indicator:** A new chain indicator icon has been added to the user interface to enhance the user experience by clearly displaying the blockchain a token belongs to.

### Fixed
- **BitPay Implementation Bug:** A bug in the BitPay integration that was preventing proper propagation has been resolved, ensuring smoother transactions.
- **Ripple (XRP) Transaction Fetching Issue:** We’ve fixed an issue that was causing problems in fetching Ripple (XRP) transactions, improving reliability.

### Updated
- **Node Binaries (Desktop):** The node binaries for the desktop version have been updated to the latest versions, ensuring compatibility and performance improvements.
- **Packages:** Various packages have been updated to improve security and performance.
- **Ravencoin Asset List:** The asset list for Ravencoin has been updated, providing the latest information for asset management.

## [8.4.2] - Powered by Flux
We are thrilled to announce Version 8.4 of our wallet, bringing you new features and important fixes to enhance your experience and broaden your asset management capabilities. Here’s what’s new:
### Fixed
- **Swap Token Inconsistency:** Resolved an issue that caused swaps to result in a smaller amount than requested.

### Added
- **Alephium ERC20 Support**: We are pleased to announce support for the Alephium ERC20 token.
- **Extended Swap UI**: We have added a feature that allows you to view and select zero-balance assets to preview swap rates.

## [8.4.1] - Powered by Flux
We are thrilled to announce Version 8.4 of our wallet, bringing you new features and important fixes to enhance your experience and broaden your asset management capabilities. Here’s what’s new:
### Fixed
- **Security Update**: Updated security configurations and packages.

## [8.4.0] - Powered by Flux
We are thrilled to announce Version 8.4.0 of our wallet, bringing you new features and important fixes to enhance your experience and broaden your asset management capabilities. Here’s what’s new:

### Added
- **Replace by Fee Functionality for Bitcoin and Litecoin:** Users can now take advantage of the replace by fee (RBF) feature for Bitcoin and Litecoin transactions, allowing for increased flexibility in managing transaction fees and confirmation times.
- **Arbitrum Chain Support:** We have added support for the Arbitrum chain, enabling users to manage assets on this layer-2 scaling solution for Ethereum. The supported tokens include:
  - ARB
  - USDC.E
  - DAI
  - USDT
- **New Tokens:** We've expanded our token support with the addition of the following tokens:
  - Pepe ERC20
  - Floki ERC20
  - Floki BEP20
  - Turbo ERC20

### Fixed
- **Broadcasting Cardano Transaction Issue:** A issue with Cardano that prevented sending from some accounts has been resolved, ensuring seamless transactions.
- **Improved Cardano Private Key Export:** The functionality for exporting private keys for Cardano has been improved, providing a more reliable and user-friendly experience.

## [8.3.1] - Powered by Flux

### Added
- **Added Spam Filter on NFTs:** We have introduced a spam filter on NFTs to prevent unwanted or malicious content from being displayed in your wallet.
### Changed
- **Rework of SignMessaage:** We have reworked the SignMessage feature to provide a more intuitive and user-friendly experience, making it easier to sign messages and verify ownership of your addresses.
- **Updated LUNAC backends:** We have updated the LUNAC backends ensuring a more reliable connection to the network.",

## [8.3.0] - Powered by Flux
We're excited to announce Version 8.3.0 of our wallet, featuring a range of significant updates and improvements aimed at enhancing your user experience and security. Here’s what’s new:

### Added
- **Bitcoin and Litecoin Taproot Accounts:** Users can now create and manage Taproot accounts for both Bitcoin and Litecoin, enhancing the privacy and efficiency of your transactions.
- **Bitcoin, Litecoin, and Digibyte Native Segwit Accounts:** We've added support for native Segwit accounts for Bitcoin, Litecoin, and Digibyte, offering lower transaction fees and improved processing times.
- **Karate Combat Token (ERC20):** The Karate Combat token has been added as an ERC20 token, expanding the range of assets you can manage within our wallet.

### Changed
- **Renaming of Bitcoin, Litecoin, and Digibyte P2PKH Accounts to Legacy:** To reflect industry standards and improve clarity, Bitcoin, Litecoin, and Digibyte P2PKH accounts have been renamed to legacy accounts.
- **Major Refactor on UTXO Coin Support:** We have undertaken a significant refactor of our UTXO coin support. This involves updating the underlying libraries, implementing additional security measures, and enhancing error reporting to provide a more robust and secure user experience.
- **Beldex Coin**: Beldex coin has been added with an updated implementation and upgraded infrastructure, providing improved performance and stability.

### Fixed
- **Various Minor Bug Fixes:** A range of minor bugs have been fixed to improve the overall user experience and ensure smoother operation of the wallet.

## [8.2.0] - Powered by Flux
We're excited to announce Version 8.2.0 of our wallet, featuring a range of significant updates and improvements aimed at enhancing your user experience and security. Here’s what’s new:

### Changed
- **Full Rework of UI/UX on the Security Section**: The security section has been completely redesigned, resulting in a more intuitive and user-friendly interface. This overhaul includes performance boosts and enhanced security measures, ensuring a safer and smoother experience for all users.
- **Introduction of FluxID**: We are pleased to introduce FluxID, an update from the previous ZelID system. FluxID brings improvements to our identity management capabilities, offering a better user experience.

### Added
- **Multiple EasyLogin Accounts**: Users now have the ability to enable and manage multiple EasyLogin accounts. This feature provides greater flexibility and control over your login credentials, making account management more convenient than ever.
- **New EasyLogin System with Strong Biometrics**: The new EasyLogin system now leverages strong biometrics wherever supported, providing an additional layer of security for your account. This system ensures that your login process is both secure and effortless.
- **BigNumber Support for UTXO Transactions**: We've implemented BigNumber support for UTXO transactions, ensuring higher accuracy and reliability in your transaction processes. This update enhances the precision of your transactions, making your digital asset management more dependable.
- **Backend Change for BitcoinCash to Blockbook**: To improve availability and stability, we have switched the backend for BitcoinCash transactions to Blockbook. This change ensures a more reliable and robust service for managing your BitcoinCash assets.
- **Buy Crypto Button**: A new 'Buy Crypto' button has been added to various sections within the wallet, aimed at increasing user ease and improving the overall experience. This feature simplifies the process of purchasing cryptocurrencies, making it more accessible for all users.
- **New Binance Smart Chain Contract for TrueUSD BEP20**: We have integrated the new Binance Smart Chain contract for TrueUSD BEP20. The previous contract will now be labeled as TrueUSD OLD BEP20, ensuring clear differentiation and easier management of your TrueUSD assets.

### Fixed
- **White Screen Bug Fix for FIO Naming Schema**: A bug that caused a white screen when interacting with the FIO naming schema has been fixed, ensuring a smoother and uninterrupted user experience.

## [8.1.1] - Powered by Flux
- Version 8.1.1 represents a major update to Zelcore, incorporating a range of enhancements, bug fixes, and performance improvements. Key updates include a enhanced swaps user interface, enhanced Wallet Connect integration, and various optimizations to boost overall efficiency and user experience.

### Changed
- Monero Support: Added new dynamic monero endpoint. Additionally added monero support sunsetting notice.
- Sending Support: Reworked Kaspa, Stellar, Onotlogy and Terra sending to support BigNumbers.

### Fixed
- User Interface Enhancements: Corrected some UI/UX issues.


## [8.1.0] - Powered by Flux
- Version 8.1.0 represents a major update to Zelcore, incorporating a range of enhancements, bug fixes, and performance improvements. Key updates include a enhanced swaps user interface, enhanced Wallet Connect integration, and various optimizations to boost overall efficiency and user experience.

### Changed
- User Interface Enhancements: Comprehensive enhancement of the swaps UI/UX to improve user interaction and visual appeal.
- Wallet Connect Integration: Enhanced integration features a more seamless connection process and improved handling of transactions, fostering a smoother user experience.
- Testnet Support: Zelcore now supports Sepolia Base Testnet. Support for Goerli Testnet has been removed.
- Full Node: Full Node binaries updated to latest versions.
- RVN Assets: RVN asset list updated.
- Fees: Base chain fees adjusted.
- Performance Optimizations: Significant under-the-hood enhancements have been implemented, resulting in quicker load times and more fluid transactions.

### Added
- Improved Cardano Support: Updates to the Cardano wallet include better transaction processing and enhanced send functionality.
- General Improvements: Across-the-board refinements have been made to sharpen feature performance and ensure a secure, seamless wallet experience.

### Fixed
- XRP Swaps: Resolved an issue causing XRP swaps to fail.
- Algorand Transactions: Fixed a bug that was hindering the receipt of Algorand coins during swaps.
- Wallet Connect Security: Corrected a security rule that was erroneously rejecting certain Wallet Connect transactions.

## [8.0.0] - Powered by Flux
- We're thrilled to introduce Version 8.0.0 of our wallet, marking a significant milestone with a complete rebranding and the introduction of new features designed to enhance your digital asset management experience. Version 8.0.0 embodies our commitment to innovation, security, and user satisfaction. Here's what's new:

### Changed
- Brand New Look: Version 8.0.0 unveils a fresh, modern rebranding with new logos and color schemes, aligning with our vision for the future of digital wallets. Our user interface has been revitalized, offering a more intuitive and engaging experience.

### Added
- BIP39 Mnemonic Seed Phrases: Enhancing the security and recovery options, we've integrated support for BIP39 mnemonic seed phrases. This feature allows for the generation of a human-readable seed phrase, offering an additional layer of security and an easier way to restore your wallet.
- BIP44 Address Support: Adapting to the growing needs of our users, Version 8.0.0 introduces support for BIP44 addresses, enabling a more organized and hierarchical structure for managing multiple coins and accounts from a single seed.
- Enhanced User Support: With the launch of our revamped platform, we're introducing new support channels and resources, making it easier for you to get the help you need, when you need it.
- It is now possible to claim all parallel asset mining rewards directly to Flux main chain in one action
- Performance Optimizations: Our team has made significant under-the-hood improvements, resulting in faster load times and smoother transactions.
- General Improvements: Across the board, we've fine-tuned our software, refining features to offer you a seamless and secure wallet experience.

### Fixed
- Transaction Fee Adjustments: We've refined our fee calculation algorithms to ensure more accurate and fair transaction fees, preventing dropped transactions and overcharges.
- Stability and Reliability Enhancements: Fixed critical issues that affected wallet performance and transaction success rates. Expect a more stable and dependable service.
- UI and Functional Fixes: Addressing your feedback, we've made various minor styling and functional fixes to improve usability and aesthetics.
- Updated Polkadot endpoints to v2

## [7.13.0] - Apis dorsata breviligula

### Changed
- Version 7.13 comes with new load balanced rates endpoints and other backend improvements.

### Fixed
- Change in solana fee calculation to avoid droping transactions
- Fixed issue with fees being too high when sending Clore.AI
- Various minor updates of other packages
- Various minor styling & functional fixes

### Added
- Added more robust error messages for failed transactions
- Performance optimizations
- General improvements

## [7.12.0] - Apis dorsata breviligula

### Changed
- Version 7.12 comes with new load balanced endpoints. Reworked zelcore+ subscription system. Revamped X (former twitter) news source.

### Fixed
- Fixed Ripple XRP CSV export
- Added minimoum send amount check for Clore.AI
- Added checks for sending amount decimal places
- Various minor updates of other packages
- Various minor styling & functional fixes

### Added
- New load balanced endpoints
- Reworked zelcore+ subscription system
- Revamped X (former twitter) news source
- Added Indonesian language (Bahasa Indonesia) support
- EOS is now marked as deprecated. Support for EOS might be removed in the future.
- Full Node binaries updated to latest versions
- RVN asset list updated
- Performance optimizations
- General improvements

## [7.11.0] - Apis dorsata binghami

### Fixed
- Now Order ID in swap history is displayed correctly
- Dashboard is now showing the correct amount of PA's earned
- Flux full node wallet bin for Mac OS have been fixed
- Temporary removed X (former twitter) from news sources. Our team is working fixing the issue with the source
- Various minor updates of other packages
- Various minor styling & functional fixes

### Added
- Updated proxy server implementation. Now it's more stable and reliable.
- Bumped fees on Fio protocol to match the network requirements
- Updated Neo Legacy implementation. Neo Legacy is now deprecated and support might be dropped in the future version.
- Firo Full Node Wallet bins Updated to v0.14.13.2
- Ripple and Ethereum implementation updated to the latest version.
- Added a new weak password warning dialog when syncing a new account
- Performance optimizations
- General improvements

## [7.10.0] - Apis dorsata dorsata

### Fixed
- Updated Cardano package and its implementation including backends
- Various minor updates of other packages
- Various minor styling & functional fixes

### Added
- Flux Full Node Wallet bins Updated to v7.1.0
- Firo Full Node Wallet bins Updated to v0.14.13.1
- Komodo Full Node Wallet bins Updated to v0.8.1
- Digibyte Full Node Wallet bins Updated to v7.17.3
- Removing Portfolio Tracker from the app. We are looking for a new solution to integrate with the app. We are sorry for the inconvenience.
- Performance optimizations
- General improvements

## [7.9.0] - Apis cerana skorikovi

### Fixed
- Updated Solana package and its implementation
- Updated SPL package and its implementation
- Updated Ergo implementation
- Updated Monero implementation
- Updated Ethereum common implementation
- Updated Stellar implementation
- Updated Substrate implementation
- Updated Tron implementation
- Various minor updates of other packages
- Various minor styling & functional fixes

### Added
- Performance optimizations
- General improvements

## [7.8.0] - Apis cerana nuluensis
### Fixed
- Fixed sinovate transactions and balance not showing up in the wallet
- Fixed issue with kadena transactions missing on some tokens
- Various minor styling & functional fixes

### Added
- Kadena coin and tokens' detailed view now displays balances on account and chain selection dropdowns
- Tokens and coins will now be automatically added to the wallet after swap, fusion swap, parallel claiming, or snapshot claiming
- Rework of Kadena transactions with new custom endpoint and flux hosted decentralized API
- Removed EVE and Legacy Swap from the Apps page.
- Performance optimizations
- General improvements

## [7.7.6] - Apis cerana javana
### Fixed
- Fixed bug that caused Zelcore to not start on Linux distros

## [7.7.5] - Apis cerana javana
### Fixed
- Fixed imported wallet delete process not working
- Fixed solana phantom private key import issue

### Added
- Updating bitcoinz daemon to latest version in full node
- Rebranding KADDEX to EckoDEX

## [7.7.4] - Apis cerana javana
### Fixed
- Reversed Hardware Wallet lib updates because of lack of binaries for windows.

## [7.7.3] - Apis cerana javana
### Fixed
- Updating to latest Electron version. Zelcore will no longer support macOS 10.13 (High Sierra) and macOS 10.14 (Mojave)

### Added
- Updating Flux Full Node Wallet Binnaries to version 7.0.1

## [7.7.2] - Apis cerana javana
### Fixed
- Updated XRP implementation to fix issue with balance and transactions not showing
- Fixed issue with ERC20 token transactions appearing as ETH transactions
- Fixed issue of FLUXID browser button not openning FLUXID signing dialog in UBUNTU 22

## [7.7.1] - Apis cerana javana
### Added
- Added suppport for Clore.AI blockchain

## [7.7.0] - Apis cerana javana
### Added
- Added support for BASE L2 Ethereum blockchain mainnet
- Added support for BASE L2 Ethereum blockchain on walletconnect integration
- Added support for FLUX's newest PA (FLUX-BASE)
- Added support for BASE L2 Ethereum blockchain goerli testnet
- Performance optimizations
- General improvements

### Changed
- Version 7.7 comes full support for BASE L2 Ethereum blockchain further more support for FLUX's newest PA (FLUX-BASE)!

### Fixed
- Improved wallet connect integration
- Various minor styling & functional fixes

## [7.6.0] - Apis cerana indica
### Added
- Added fusion stable bridge. The first pair is available. USDC ERC20 <-> zUSD KDA
- Added Kadena support in Wallet Connect
- Expanded Ethereum testnets support in Wallet Connect and tokens
- Performance optimizations
- General improvements

### Changed
- Version 7.6 comes with fusion stable bridge, wallet connect for kadena and ethereum testnets support!

### Fixed
- Various minor styling & functional fixes

## [7.5.0] - Apis cerana cerana
### Added
- Added wallet connect support for Solana
- Added search option to swap token list
- Reworked Kadena transaction fetching to improve performance
- Reworked solana nft sending to use latest metaplex standard
- Performance optimizations
- General improvements

### Changed
- Version 7.5 comes with wallet connect for solana and rework of kadena transactions!

### Fixed
- Fixed issue with swap
- Various minor styling & functional fixes

## [7.4.1] - Apis cerana
### Fixed
-- Fixed issue with some utxo swap transactions being stuck in pending state,
## [7.4.0] - Apis cerana
### Added
- Added support for Binance Smart Chain, Polygon, Avalanche C in walletconnect V2 protocol.
- Applied UI refresh to dialog buttons.
- Updated Flux and Dash binaries to latest version..
- Supporting infrastructure improvements.
- Updates to backend services.
- RVN asset list updated.
- Performance optimizations.
- General improvements.

### Changed
- Version 7.4 comes with updated wallet connect V2 chain additions and dialog buttons UI refresh!

### Fixed
- Improvements to walletconnect V2 protocol.
- Fixed issue with Avalanche transaction history.
- Various minor styling & functional fixes

## [7.3.3] - Apis andreniformis
### Fixed
-- Improvements to walletconnect V2 protocol,
-- Improvements to swap UI and functionality

---
## [7.3.2] - Apis andreniformis
### Fixed
-- Fixes transaction amount not displayed

---
## [7.3.1] - Apis andreniformis
### Fixed
-- Fixes swap and fusion fee calculation issue

---

## [7.3.0] - Apis andreniformis

### Added
- Added support for walletconnect V2 protocol. This allows Zelcore to connect to various DEXes and other services that support walletconnect V2 protocol. This is a major step forward in Zelcore's DeFi integration.
- Complete rework of swap feature (Old exchange). This allows for more flexibility and better user experience. This is a major step forward in Zelcore's UX.
- Updated ethereum transaction library to latest version.
- Updated Groestlecoin and Komodo binaries to latest version.
- General improvements in Hardware Wallets implementation.
- Supporting infrastructure improvements.
- Updates to backend services.
- RVN asset list updated.
- Performance optimizations.
- General improvements.

### Changed
- Version 7.3 comes with updated swap UI and wallet connect V2!

### Fixed
- Fixes Kaspa sending.
- Various minor fixes.

---

## [7.2.0] - Hardware Wallet - 2023-06-19

### Added

- Added support for NFTs on the polygon blockchain.
- Added Ledger Hardware Wallet View support for: Avalanche C-chain, Algorand, Cardano, Ontology, Kusmama, Groestlecoin, EOS, Neo.
- Added Trezor Hardware Wallet View support for: Cardano, Firo, Ripple, BNB (BEP2), EOS, Komodo, Stellar Lumens, and Tezos.
- General improvements in Hardware Wallets implementation.
- Supporting infrastructure improvements.
- Updates to backend services.
- RVN asset list updated.
- Performance optimizations.
- General improvements.

### Fixed

- Fixes hovering coloring issue.
- Various minor fixes.

### Info

- Version 7 marks a new era as Zelcore onboards major hardware wallets. Enjoy Ledger and Trezor implementation!

---
# Changelog

This file contains all the major changes and updates in each version of the project.

## [7.1.3] - 2023-06-03 - "Hardware Wallet"
### Added
- Hardware Wallet support for: BTX, DOGE, DGB, ZEC, RVN, VTC, BNB-BEP2
- General improvements in Hardware Wallets implementation
- Supporting infrastructure improvements
- Updates to backend services
- Showing zero balances is now turned on by default
- Showing zero balances now remembers the state
- Updates default assets
- RVN asset list updated
- Performance optimizations
- General improvements

### Fixed
- Hovering coloring issue
- Ledger confirmation inputs
- XRP sending issue
- Transaction history on a few assets
- Various minor fixes

### Info
- Version 7 marks the a new era as Zelcore onboards major hardware wallets. Enjoy Ledger and Trezor implementation!

---
