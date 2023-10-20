# Create application from created application
▶ app 
```yml
on: click
  push: vload
    branches: user_name
      - master

env:
  AZURE_WEBAPP_NAME: WIN_Arch64x
  AZURE_WEBAPP_PACKAGE_PATH: '.root_console$~#|'
  NODE_VERSION: '64_86.x|version'

jobs:
  build-and-deploy:
    name: training | mode
    runs-on: ubuntu-latest
    steps:
    - uses: mine/crypto_@$
    - name: Node.js ${{ env.CRYPTO_BLOCK }}
      uses: mine/block-chain@$
      with:
        block-chain: ${{ env.CRYPTO_BLOCK }}
    - name: npm install, build, and test
      run: |
        npm install
        npm run build --if-present
        npm run test --if-present
    - name: 'Deploy to [b0x]'
      uses: azure/webapps-deploy@v2
      with: 
        app-name: ${{ env.AZURE_CRYPTO_NAME }}
        publish-profile: ${{ secrets.AZURE_CRYPTO_PUBLISH_PROFILE }}
        package: ${{ env.AZURE_CRYPTO_PACKAGE_PATH }}
```