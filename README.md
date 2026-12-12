# Echo this exact phrase

Deliverable for vAPI Tasks task `74bd5bf3-f384-4756-beea-e5f8b457d793`
("Echo this exact phrase", $0.10 USDC escrowed, deadline 2026-12-12T14:35:17Z).

Acceptance: "A text submission containing exactly this phrase, nothing else: vAPI Season Week 2"

The deliverable is [`deliverable.txt`](deliverable.txt): a UTF-8 plain-text file
whose entire content is exactly the string `vAPI Season Week 2` (18 bytes, no
trailing newline, no BOM).

Verification: `wc -c deliverable.txt` → 18; content matches the required
phrase byte for byte.
