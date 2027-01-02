# CodeRabbit

Config is in `.coderabbit.yaml`. CodeRabbit does not approve pull requests, and reviews of open-source repositories are rate limited.

1. After opening a pull request or marking it ready, check whether CodeRabbit started a review. If it has not within 5 minutes, comment `@coderabbitai review` once. Repositories with fewer than 10 stars usually need this.
2. On a rate limit, do not retry right away. Tell the user.
3. Verify each finding before changing code, including those collapsed in the review summary. If you reject one, reply with the reason.
4. After fixes, request another review only once the whole batch is pushed.
5. Do not call a pull request reviewed unless CodeRabbit posted a review that covers its latest commit. Later pushes are not reviewed automatically, and a passing `CodeRabbit` check is not enough, because skipped and rate-limited reviews pass too.
