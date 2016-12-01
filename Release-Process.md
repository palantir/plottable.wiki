1. Pull the latest **`develop`**. Cut the release branch from **`develop`**: `git co -b release-{VERSION}`.
2. Push release branch to Github.
3. Regression pass.
4. If necessary, create hotfixes and merge them into the release branch.
5. Run the release script on the release branch locally (`grunt release:minor` or `grunt release:patch`, as necessary).
6. Push the resulting commit to the release branch.
7. Merge the release branch into **`develop`** and **`master`** using Pull Requests. It's best to add " --> develop" or " --> master" to the end of the Pull Request title so it's easy to tell them apart from the Pull Requests page.
![pullrequestbutton](https://cloud.githubusercontent.com/assets/1440449/6310873/45a0f146-b910-11e4-9775-72e72d71fa0c.png)
![creatingpr](https://cloud.githubusercontent.com/assets/1440449/6310875/45b190fa-b910-11e4-988d-3f39f9a7d124.png)
8. Create the release (aimed at **`master`**), tagged {VERSION}. Add release notes based on the [Release Notes Style Guide](https://github.com/palantir/plottable/wiki/Release-Notes-Style-Guide). Attach **plottable.zip**:

![releasenotes_800](https://cloud.githubusercontent.com/assets/1440449/7335156/571b28b0-eb60-11e4-93b2-a4b26b27f19b.png)

