# General Setup

1. Follow setup here: 

[Installation and Running](https://github.com/sloalchemist/potions/wiki/Installation-and-Running)

2. Install Required Extensions

For an improved experience, consider installing these VS Code extensions:

* [Jest](https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest): Provides inline test feedback in your editor.
* [Jest Runner](https://marketplace.visualstudio.com/items?itemName=firsttris.vscode-jest-runner): Provides a streamlined interface for running Jest tests directly in your editor.

# Creating a Test File

1. Use `beforeEach()` for setting up stuff before each test or `beforeAll()` for setting up once for all tests. This can be used to make villages or creating worlds. 

### Testing Template

You can use these [Testing Templates](https://github.com/sloalchemist/potions/blob/main/packages/server/test/template) as a good starting point to making a clean test file with good organization and setup for mobs and items

# Testing / Coverage Tips

### Coverage

Use `pnpm test --coverage` to see test coverage for each file. This helps identify bugs early-on and ensures well-tested code.

Format of a coverage test:


File                | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
---------------------|---------|----------|---------|---------|-------------------
src/utils.js       |   90.00 |    85.00 |   88.89 |   90.00 | 12, 19-21
src/api.js         |   75.00 |    70.00 |   66.67 |   75.00 | 8-10, 23-25
---------------------|---------|----------|---------|---------|-------------------
Total              |   85.00 |    80.00 |   83.33 |   85.00 |
---------------------|---------|----------|---------|---------|-------------------


Below is an example of the converse output on `pnpm run test`. In addition to passing 7/7 tests, you can also see the test coverage report included.

<img width="796" alt="Screenshot 2025-01-29 at 11 04 04 AM" src="https://github.com/user-attachments/assets/0e482776-f35d-48ff-9d09-549003af1812" />

### Coverage Infrastructure

This project uses [Otterwise](https://otterwise.io) for test coverage tracking and badge generation. The setup includes:

1. **Automated Coverage Collection**:
   * Each package generates its own coverage report during test execution
   * Reports are saved in each package's `build/logs` directory
   * During CI, reports are merged using `istanbul-merge`
   * The merged report is converted to Clover format and uploaded to OtterWise

2. **Coverage Badge Integration**:
   * Badges automatically update on each PR and merge to main
   * Coverage trends are tracked over time
   * Badge shows the overall coverage percentage

### Adding Coverage Badges

1. In the root README.md, we now have a live test coverage badge:

[![OtterWise Coverage](https://img.shields.io/endpoint?url=https://otterwise.app/badge/github/sloalchemist/potions/coverage)](https://otterwise.app/github/sloalchemist/potions)

This links to OtterWise's Coverage Tracking as well as showing status to users. 

2. The badge will automatically update when:
   * Pull requests are created/updated
   * Changes are merged to main
   * Coverage reports are uploaded via CI

### Project Structure

The project uses `pnpm` as the package manager with a monorepo structure. The root `package.json` orchestrates all packages:

```json
{
  "scripts": {
    ...
    "test": "pnpm -r run test",          // Runs tests in all packages
    "test:silent": "pnpm -- test --silent",
    "coverage": "pnpm -- test:silent --coverage --coverageDirectory=build/logs",
    ...
  }
}
```

The `-r` flag runs commands recursively in all packages. Each package defines its own implementation of these scripts.

Using `--` will add flags to other scripts. i.e. `test:silent` runs test with an appended `--silent` flag. 

### GitHub Workflow Integration

The CI workflow (`ci.yml`) handles test execution and coverage reporting:

1. Runs on:
   * Pull requests to main
   * Pushes to main

2. Key steps:
   ```yaml
   - name: Run Test Coverage
     run: pnpm coverage

   - name: Merge Coverage Reports
     run: |
       mkdir -p build/logs
       pnpx istanbul-merge --out coverage.json packages/**/build/logs/coverage-final.json
       npx istanbul report --include coverage.json --dir build/logs clover

   - name: Upload Coverage
     env:
       OTTERWISE_TOKEN: ${{ secrets.OTTERWISE_TOKEN }}
     run: bash <(curl -s https://raw.githubusercontent.com/getOtterWise/bash-uploader/main/uploader.sh) --repo-token "$OTTERWISE_TOKEN"
   ```

### Server Tests!

#### Using Common Setup
The `commonSetup()` function is defined in the `testSetup.ts` file. It initializes the test environment, including the world description, database, and other necessary components. Using this setup will eliminate unnecessary world creation in server test files.

Here is an example from `mob.test.ts`:

```typescript
beforeEach(() => {
  commonSetup();
  Community.makeVillage('alchemists', 'Alchemists guild');
  mobFactory.loadTemplates(world.mobTypes);
});
```

By using the `commonSetup()` function, you can ensure that the test environment is consistently initialized for each test. This approach reduces redundancy and makes your tests more maintainable.

`beforeEach()` also ensures that this setup happens before each test. 

### Client Tests

Work in progress... Currently focusing on server tests.


### Note to students:

This documentation will continue to evolve as we refine our testing approach, so stay tuned for updates! 