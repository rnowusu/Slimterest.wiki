State

state = {
	entities: {
		users: {
			1: {
				id: 1,
				username: "RyanO",
				imgUrl: 'picOfmeUrl'
			},
			2: {
				id: 2,
				username: "patpat",
				imgUrl: 'picOfpatpatUrl'
			},
			3: {
				id: 3,
				username: "HiThere",
				imgUrl: 'picOfHiThereUrl'
			}
		},
		pins: {
			1: {
				id: 1,
				pictureUrl: 'pinUrl...',
				siteUrl: 'siteUrl...',
				description: "throw some text here",
				category: "tech?"
			},
			2: {
				id: 2,
				pictureUrl: 'pinUrl...',
				siteUrl: 'siteUrl...',
				description: "throw some text here",
				category: "code?"
			},
			3: {
				id: 3,
				pictureUrl: 'pinUrl...',
				siteUrl: 'siteUrl...',
				description: "throw some text here",
				category: "crypto?"
			}
		},
		boards: {
			1: {
				id: 1,
				name: 'Cool Board',
				pinIds: [1,4,5,7], //probably not in arr format but idk
				userId: 2
			},
			2: {
				id: 2,
				name: 'Cool Board 2',
				pinIds: [2,3,8,9], //probably not in arr format but idk
				userId: 2
			}
		}
	},
	ui: {
		loading: true/false
	},
	errors: {
		login: ["Incorrect Credentials"],
		pin: ["Pin fields can't be blank"]
	},
	session: {
		id: 3
	}
}

