# ERC-721

<!DOCTYPE html>
<html>
<head>
  <title>Sepolia NFT Minter</title>
  <script src="https://cdn.jsdelivr.net/npm/ethers@5.7.2/dist/ethers.min.js"></script>
</head>
<body>
  <h2>🎨 Mint NFT on Sepolia</h2>
  <button onclick="connectWallet()">🔌 Connect Wallet</button>
  <p id="wallet"></p>
  <input type="text" id="tokenURI" placeholder="Enter IPFS Metadata URI">
  <button onclick="mint()">🪄 Mint NFT</button>
  <p id="status"></p>

  <script>
    const contractAddress = "YOUR_DEPLOYED_CONTRACT_ADDRESS"; // Replace this after deploying
    const contractABI = [
      "function mintNFT(address recipient, string memory tokenURI) public returns (uint256)"
    ];

    let signer, contract;

    async function connectWallet() {
      if (window.ethereum) {
        await ethereum.request({ method: 'eth_requestAccounts' });
        const provider = new ethers.providers.Web3Provider(window.ethereum);
        signer = provider.getSigner();
        document.getElementById("wallet").innerText = "Connected: " + await signer.getAddress();
        contract = new ethers.Contract(contractAddress, contractABI, signer);
      } else {
        alert("Please install MetaMask!");
      }
    }

    async function mint() {
      const tokenURI = document.getElementById("tokenURI").value;
      if (!tokenURI) return alert("Enter a valid token URI");

      const address = await signer.getAddress();
      const tx = await contract.mintNFT(address, tokenURI);
      document.getElementById("status").innerText = "Minting... (wait for confirmation)";
      await tx.wait();
      document.getElementById("status").innerText = `✅ NFT Minted! Tx: ${tx.hash}`;
    }
  </script>
</body>
</html>
