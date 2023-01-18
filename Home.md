Welcome to the nextjs-starter wiki!

# Figma tokens integration workflow: 
 We are using [Tokens studio plugin](https://www.figma.com/community/plugin/843461159747178978/Tokens-Studio-for-Figma-(Figma-Tokens)) for making use of design tokens in the design file. Check [token studio documentation](https://docs.tokens.studio/) to see how to make use of tokens and sync with gitHub. Make sure the tokens you create are compatible with [ant-design workflow](https://ant.design/docs/react/customize-theme#advanced)

The design tokens are transformed into JSON output through GitHub actions with the help of [figma-tokens-sync addon plugin](https://www.antforfigma.com/figma-tokens-sync) or can also be transformed locally, follow the installation steps to make it work. 

## Steps to follow for token transformation: 
Install Tokens Transformer

1. Add the dependency: `npm install figma-tokens-transformer --save-dev`
2. Create the configuration file using CLI: `npx figma-tokens-transformer configure`
    1. Enter the serial key (you will find it in your receipt after purchase)
    2. Enter your email address if prompted (the one you’ve used to purchase the Figma Tokens Sync)
    3. Select version 5.
    4. Set the token source to json file that needs to be transformed e.g: `src/tokens/tokens.json`
    5. Set the target directory e.g: `src/tokens`
3. Add `tokens-transformer.secret.json` line to `.gitignore` file. This file should only stay on your local and will be used in case you want to run the transformation locally. 
4. Add  LICENSE_KEY and LICENSE_EMAIL as secret keys inside github's settings/secrets/actions settings 
5. To transform tokens locally, run: npx figma-tokens-transformer transform 


