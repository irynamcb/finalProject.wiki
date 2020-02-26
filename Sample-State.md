# Normalize State

```javascript
{
	posts: {
		1: {
			id: 1,
			body: "Body",
			authorId: 1,
			createdAt: 01 / 01 / 2020,
			parentId: null,
			comments: [1, 2],
			likes: [1, 2]
		}
	},
	comments: {
		1: {
			id: 1,
			authorId: 2,
			postId: 1,
			body: "This is a comment",
			createdAt: 01 / 01 / 2020,
			comments: null,
			likes: [3]
		},
		2: {
			id: 2,
			authorId: 3,
			postId: 1,
			body: "This is another comment",
			createdAt: 01 / 02 / 2020,
			comments: null,
			likes: null
		}
	},
	likes: {
		1: {
			id: 1,
			authorId: 2,
			postId: 1,
			commentId: null,
			createdAt: 01 / 01 / 2020,
		},
		2: {
			id: 2,
			authorId: 3,
			postId: 1,
			commentId: null,
			createdAt: 01 / 02 / 2020,
		},
		3: {
			id: 3,
			authorId: 1,
			postId: null,
			commentId: 1,
			createdAt: 01 / 02 / 2020,
		}
	},
	users: {
		1: {
			id: 1,
			firstName: "John",
			lastName: "Smith",
			email: "john_smith@gmail.com",
			passwordDigest: "FDRT456RF7",
			sessionToken: "123456783445",
			createdAt: 01 / 01 / 2020,
			updatedAt: 01 / 01 / 2020,
			userInfo: 1,
			posts: [1],
			comments: null,
			likes: [3],
			friends: [2, 3]
		},
		2: {
			id: 2,
			firstName: "Jack",
			lastName: "Jones",
			email: "jack_jones@gmail.com",
			passwordDigest: "GHJTY456GH",
			sessionToken: "45678342534",
			createdAt: 01 / 02 / 2020,
			updatedAt: 01 / 02 / 2020,
			userInfo: 2,
			posts: null,
			comments: [1],
			likes: [1],
			friends: [1, 3]
		},
		3: {
			id: 3,
			firstName: "Brian",
			lastName: "Collins",
			email: "brian_collins@gmail.com",
			passwordDigest: "FGDERF123FG",
			sessionToken: "4567883456789",
			createdAt: 01 / 03 / 2020,
			updatedAt: 01 / 03 / 2020,
			userInfo: 3,
			posts: null,
			comments: [2],
			likes: [2],
			friends: [1, 2]
		}
	},
	userInfo: {
		1: {
			id: 1,
			userId: 1,
			gender: "male",
			birthDate: 01 / 01 / 2020,
			about: "This is my bio",
			education: "",
			location: "Seattle"
		},
		2: {
			id: 2,
			userId: 2,
			gender: "male",
			birthDate: 01 / 02 / 2020,
			about: "This is my awesome bio",
			education: "",
			location: "San Francisco"
		},
		3: {
			id: 3,
			userId: 3,
			gender: "male",
			birthDate: 01 / 03 / 2020,
			about: "This is the best bio",
			education: "University of Washington",
			location: "Seattle"
		}
	},
	friends: {
		1: {
			id: 1,
			userId: 1,
			friendId: 2,
			status: "approved"
		},
		2: {
			id: 2,
			userId: 1,
			friendId: 3,
			status: "approved"
		},
		3: {
			id: 3,
			userId: 2,
			friendId: 3,
			status: "approved"
		}
	}
}
```