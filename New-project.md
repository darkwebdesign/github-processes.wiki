### Creating repository

1. Create GitHub repository [![](assets/images/link.gif)](https://github.com/organizations/darkwebdesign/repositories/new)
   * Repository name: `[repository-name]`
   * Description: `[Description]`

### Initializing repository

1. Clone repository via SSH
2. Setup Git user configuration (if needed)
3. Add default files from templates [![](assets/images/link.gif)](https://github.com/darkwebdesign/github-processes/tree/main/templates)
4. Push changes to _main_

### Branch restrictions

1. Configure branch restrictions for _main_ (_GitHub: Repository settings » Code and automation » Branches_)
   * Branch name pattern: `main`
   * Protect matching branches:
     * [x] Lock branch
1. Configure branch restrictions for release branches (_GitHub: Repository settings » Code and automation » Branches_)
   * Branch name pattern: `[0-9].[0-9]`
   * Protect matching branches:
     * [x] Require a pull request before merging
     * [x] Require signed commits
     * [x] Lock branch
     * [x] Do not allow bypassing the above settings

### Documentation

1. Configure Pages (_GitHub: Repository settings » Code and automation » Pages_)
   * Source: `Deploy from branch`
   * Branch: `main` `/docs`
2. Add default files from templates [![](assets/images/link.gif)](https://github.com/darkwebdesign/github-processes/tree/main/templates)
3. Push changes to _main_

### Project Board

1. Create project board
2. Make board publicly visible (_GitHub: Project settings » Danger zone » Visibility_)
3. Configure columns:
   * ![](https://dummyimage.com/16x16/ddf4ff/ddf4ff.png) **Backlog**: Issues in this lane are scheduled for any of the upcoming releases, but not yet ready to be picked up.
   * ![](https://dummyimage.com/16x16/dafbe1/dafbe1.png) **Ready**: Issues in this lane are ready to be picked up.
   * ![](https://dummyimage.com/16x16/fff8c5/fff8c5.png) **In Progress**: Issues in this lane are in progress.
   * ![](https://dummyimage.com/16x16/ffebe9/ffebe9.png) **In Test**: Issues in this lane are being tested.
   * ![](https://dummyimage.com/16x16/fbefff/fbefff.png) **Closed**: Issues in this lane are closed and will be released in any of the next releases.
4. Configure workflows (_GitHub: Project settings » Workflows_):
   * **Item added to project** → Status: Backlog
   * **Item reopened** → Status: Backlog
   * **Item closed** → Status: Closed
   * **Pull request merged** → Status: Closed
5. Add field _Milestone_ (_GitHub: Project view settings » Configuration » Fields_):
6. Set slice to _Milestone_ (_GitHub: Project view settings » Configuration » Slice by_):
