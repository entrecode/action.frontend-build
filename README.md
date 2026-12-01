# action.frontend-build

GitHub composite action for frontend-build

## example

```yaml
deploy:
    runs-on: ubuntu-latest
    
    permissions:
      contents: read
      packages: read   # npm.pkg.github.com with the GITHUB_TOKEN

    needs: build

    steps:
    - name: frontend build and upload action
      id: build-frontend-action
      uses: entrecode/action.frontend-build@latest
      with:
        NODE_VERSION: ${{ vars.NODE_VERSION }}      # optional - default is 'latest'
        WORKING_DIRECTORY: ${{ vars.WORKING_DIRECTORY }}
        BUCKET_NAME: ${{ vars.BUCKET_NAME }}
        OUTPUT_PATH: ${{ vars.OUTPUT_PATH }}        # optional - default is 'dist'
```

## inputs


| Name                | Type     | Description                                                                                                                |
|---------------------|----------|----------------------------------------------------------------------------------------------------------------------------|
| `NPM_TOKEN`         | String   | Optional. Token for `npm.pkg.github.com`. Default: the `GITHUB_TOKEN` of the run                                           |
| `PAT`               | String   | Deprecated. Used for `npm.pkg.github.com` only if `NPM_TOKEN` is empty                                                     |
| `NODE_VERSION`      | String   | NODE_VERSION for Project - default is `latest`. Examples: 16.x, 10.15.1, >=10.15.0, lts/Hydrogen, 16-nightly, latest, node |
| `WORKING_DIRECTORY` | String   | WORKING_DIRECTORY of the project. Examples: `apps/app_name/admin`, `admin`                                                 |
| `BUCKET_NAME`       | String   | Default-Name of the s3 bucket without `-stage` or `-prod`                                                                  |
| `OUTPUT_PATH`       | String   | OUTPUT_PATH of the build - default is `dist`                                                                               |

Private `@entrecode` packages are read with the `GITHUB_TOKEN`: the job needs `packages: read`, and a private package from another repo must grant this repo read access (package settings → "Manage Actions access"). `NODE_VERSION`, `WORKING_DIRECTORY`, `BUCKET_NAME` and `OUTPUT_PATH` are defined in GitHub as action-variables. `NODE_VERSION` and `OUTPUT_PATH` are not required.
