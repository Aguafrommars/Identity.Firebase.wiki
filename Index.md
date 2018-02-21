`{`
	`"rules": {`
		`"users": {`
			`".indexOn": ["NormalizedEmail", "NormalizedUserName"]`
		`},`
		`"roles": {`
			`".indexOn": "NormalizedName"`
		`},`
		`"users-roles": {`
			`".indexOn": ["UserId", "RoleId"]`
		`},`
		`"user-claims": {`
			`".indexOn": ["UserId", "ClaimType"]`
		`},`
		`"user-logins": {`
			`".indexOn": ["ProviderKey", "UserId"]`
		`}`
	`}`
`}`
