# Krypt---Web-3.0-Blockchain-Application



Krypt is a decentralized application (dApp) built with React, Solidity, and Tailwind CSS that enables users to connect their MetaMask wallet and send Ethereum transactions. Each transaction is displayed alongside an engaging GIF and permanently recorded on the blockchain.

Table of Contents

Features

Demo

Tech Stack

Installation

Usage

Smart Contract & Deployment

Roadmap

Contributing

License & Contact

Features

MetaMask integration: Connect your wallet and interact with the Ethereum blockchain.

Send ETH with flair: Attach a GIF to each transaction for playful visual feedback.

Transaction history: View a list of your latest transactions along with corresponding GIFs.

Persistent blockchain logging: Every transaction is recorded immutably on-chain.

Demo

(Add a screenshot or GIF here)
Illustrates the key functionality—connecting your wallet, sending ETH, and viewing transactions.

Tech Stack

Frontend: React (Vite) + Tailwind CSS

Blockchain: Solidity smart contract

API: Giphy API (for GIF fetching)

Deployment: (e.g. Vercel / Netlify), depending on your setup

Installation

Clone the repository:

git clone https://github.com/jainil0803/Krypt---Web-3.0-Blockchain-Application.git
cd Krypt---Web-3.0-Blockchain-Application


Install dependencies:

npm install


Run the development server:

npm run dev

Usage

Open the app in your browser.

Click Connect Wallet to link your MetaMask account.

Use the form to:

Enter the recipient's Ethereum address

Specify the amount of ETH to send

(Optional) Add a message

Select a GIF (powered by the Giphy API)

Submit the transaction and confirm via MetaMask.

View your transaction history displayed with associated GIFs.

Smart Contract & Deployment

Contract Address: (Add your deployed contract address here)

Network Used: (e.g., Ethereum Goerli, Sepolia, etc.)

Etherscan Link: (Provide a link to the contract on Etherscan for transparency)

Tips:

Ensure your contract is deployed on a recognized Testnet (Goerli, Sepolia, etc.) and users can access it easily 
Hack Quest
.

Document the contract address and include a scan URL to improve trust and usability 
Hack Quest
.

Roadmap

 Add user-friendly transaction confirmations (loading state, error/success feedback)

 Improve UI/UX and add animations for enhanced engagement

 Deploy frontend on a live host (e.g., Vercel) and link it here

 Add Read-Only mode via Alchemy/Infura to preview transactions before wallet connection 
Reddit

Contributing

Contributions are welcome!

Fork the repo

Create a feature branch (git checkout -b feature/YourFeature)

Commit changes (git commit -m "Add feature")

Push and open a Pull Request

See more details in [CONTRIBUTING.md] (if you plan to add one).

License & Contact

License: [MIT License] (or whichever license you prefer)

Contact: Feel free to reach out at [your-email@example.com
] or open an issue/pull request for discussions.
