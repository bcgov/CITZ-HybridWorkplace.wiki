[HWP Data Models](https://github.com/bcgov/CITZ-HybridWorkplace/tree/main/app/server/models)
```
## User

const User = new mongoose.Schema(
  {
    name: { type: String, required: true, unique: true },
    email: { type: String, required: true, unique: true },
    password: { type: String, required: true },
    refresh_token: { type: String },
    first_name: { type: String },
    last_name: { type: String },
    title: { type: String },
    bio: { type: String },
    communities: [
      {
        type: mongoose.Schema.Types.ObjectId,
        ref: "Communities",
      },
    ],
  },
  { collection: "user" }
);

const model = mongoose.model("User", User);

## Community

const Community = new mongoose.Schema(
  {
    title: { type: String, required: true, unique: true },
    description: { type: String, required: true },
    creator: { type: String, required: true },
    members: [
      {
        type: mongoose.Schema.Types.ObjectId,
        ref: "User",
      },
    ],
    rules: { type: String, required: true },
    tags: [{ tag: String, count: Number }],
  },
  { collection: "community" }
);

const model = mongoose.model("Community", Community);

## Posting

const Post = new mongoose.Schema(
  {
    title: { type: String, required: true },
    message: { type: String, required: true },
    creator: { type: String, required: true },
    community: { type: String, required: true },
    pinned: { type: Boolean },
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
  },
  { collection: "post" }
);

const model = mongoose.model("Post", Post);```


[data modeling ](https://www.mongodb.com/docs/manual/core/data-modeling-introduction/#:~:text=MongoDB%20documents%20make%20it%20possible,denormalized%20data%20model%20is%20optimal.).