# Findings
Concatenated SQL; direct password comparison; hardcoded SMTP credential (value omitted; rotate); product update omits CategoryID and ProductImage; upload before validation; checkout lacks explicit transaction and exports before clearing cart; pagination initializes Id but reads pid. No runtime tests.
