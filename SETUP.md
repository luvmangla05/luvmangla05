# Setup (about 5 minutes)

1. **Create the special repo**: on GitHub, create a new **public** repo named exactly `luvmangla05` (same as your username). Tick "Add a README".
2. **Upload everything** from this zip into the repo root, keeping the folders:
   ```
   README.md
   assets/portrait.svg
   .github/workflows/snake.yml
   .github/workflows/profile-3d.yml
   .github/workflows/summary-cards.yml
   ```
   (If you upload through the browser, drag in the folders. GitHub keeps the paths. On some systems `.github` is hidden, so turn on "show hidden files" first.)
3. **Allow Actions to push**: go to Repo → Settings → Actions → General → Workflow permissions, choose **Read and write permissions**, then click Save.
4. **Run the workflows once**: go to the Actions tab and run each of **Snake animation**, **3D contribution graph** and **Profile summary cards** with "Run workflow". After this they refresh on their own every day.
5. **Fill in your links**: in README.md, search for `YOUR-` and replace the LinkedIn, email, portfolio and LeetCode placeholders.

Optional: to include private-repo stats in the summary cards, create a classic Personal Access Token (scopes `repo`, `read:user`). Add it under Settings → Secrets → Actions as `SUMMARY_GITHUB_TOKEN`.

Until step 4 finishes, the stats, 3D graph and snake images will show as broken. That's expected.
