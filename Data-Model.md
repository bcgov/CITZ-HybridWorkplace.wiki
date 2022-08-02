[HWP Data Models](https://github.com/bcgov/CITZ-HybridWorkplace/tree/main/app/server/models)

## User

```
const User = new mongoose.Schema(
  {
    username: { type: String, required: true, unique: true },
    email: { type: String, required: true, unique: true },
    password: { type: String },
    refreshToken: { type: String },
    role: { type: String },
    online: { type: Boolean },
    postCount: { type: Number },
    firstName: { type: String },
    lastName: { type: String },
    title: { type: String },
    ministry: { type: String },
    avatar: {
      avatarType: String,
      image: String,
      gradient: Boolean,
      colors: { primary: String, secondary: String },
    },
    bio: { type: String },
    registeredOn: { type: String, required: true },
    communities: [{ community: String, engagement: Number, removed: Boolean }],
    notificationFrequency: { type: String },
    isInMailingList: { type: Boolean },
    interests: [String],
  },
  { collection: "user" }
);
```
`const model = mongoose.model("User", User);`


## Community
```
const Community = new mongoose.Schema(
  {
    title: { type: String, required: true, unique: true },
    description: { type: String, required: true },
    resources: { type: String },
    creator: { type: String, required: true },
    creatorName: { type: String },
    creatorUsername: { type: String },
    createdOn: { type: String, required: true },
    latestActivity: { type: String },
    removed: { type: Boolean },
    memberCount: { type: Number },
    members: [
      {
        type: mongoose.Schema.Types.ObjectId,
        ref: "User",
      },
    ],
    rules: [{ rule: String, description: String }],
    tags: [{ tag: String, description: String, count: Number }],
    flagCount: { type: Number },
    latestFlagTimestamp: { type: String },
    flags: [
      {
        flag: String,
        flaggedBy: [
          {
            type: String,
          },
        ],
      },
    ],
    moderators: [
      {
        userId: String,
        name: String,
        username: String,
        permissions: [String],
      },
    ],
    kicked: [
      {
        userId: String,
        period: String,
        periodEnd: String,
      },
    ],
  },
  { collection: "community" }
);
```
`const model = mongoose.model("Community", Community);`


## Post
```
const Post = new mongoose.Schema(
  {
    title: { type: String, required: true },
    message: { type: String, required: true },
    creator: { type: String, required: true },
    creatorName: { type: String },
    creatorUsername: { type: String },
    community: { type: String, required: true },
    pinned: { type: Boolean },
    createdOn: { type: String, required: true },
    commentCount: { type: Number },
    availableTags: [String],
    hidden: { type: Boolean },
    removed: { type: Boolean },
    tags: [
      {
        tag: String,
        taggedBy: [
          {
            type: mongoose.Schema.Types.ObjectId,
            ref: "User",
          },
        ],
      },
    ],
    flagCount: { type: Number },
    latestFlagTimestamp: { type: String },
    flags: [
      {
        flag: String,
        flaggedBy: [
          {
            type: String,
          },
        ],
      },
    ],
  },
  { collection: "post" }
);
```
`const model = mongoose.model("Post", Post);`


## Comment
```
const Comment = new mongoose.Schema(
  {
    message: { type: String, required: true },
    creator: { type: String, required: true },
    creatorName: { type: String },
    creatorUsername: { type: String },
    post: { type: String, required: true },
    community: { type: String, required: true },
    createdOn: { type: String, required: true },
    hidden: { type: Boolean },
    removed: { type: Boolean },
    replyTo: { type: String },
    hasReplies: { type: Boolean },
    edits: [{ precursor: String, timeStamp: String }],
    upvotes: {
      count: Number,
      users: [
        {
          type: mongoose.Schema.Types.ObjectId,
          ref: "User",
        },
      ],
    },
    downvotes: {
      count: Number,
      users: [
        {
          type: mongoose.Schema.Types.ObjectId,
          ref: "User",
        },
      ],
    },
    flagCount: { type: Number },
    latestFlagTimestamp: { type: String },
    flags: [
      {
        flag: String,
        flaggedBy: [
          {
            type: String,
          },
        ],
      },
    ],
  },
  { collection: "comment" }
);
```
`const model = mongoose.model("Comment", Comment);`


[data modeling ](https://www.mongodb.com/docs/manual/core/data-modeling-introduction/#:~:text=MongoDB%20documents%20make%20it%20possible,denormalized%20data%20model%20is%20optimal.).