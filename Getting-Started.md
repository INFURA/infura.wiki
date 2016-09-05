
`
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>INFURA test</title>
	<script src="http://rawgit.com/ethereum/web3.js/0.16.0/dist/web3.min.js"></script>

	<script>
		function init() {				
				// If there isn't then set a provider
				//document.write('<h2>INFURA Block Test</h2>');
				var ethstats_block = "<?php echo $latest_block_ETH ?>";

				web3 = new Web3(new Web3.providers.HttpProvider("https://mainnet.infura.io/WUEHLER"));
				var infura_block = web3.eth.blockNumber;
				document.write('Latest Block Ethstats: ' +  ethstats_block + '<br>');
				document.write('Latest Block INFURA: ' +  infura_block + '<br><br>');
				
				var diff = ethstats_block - infura_block;
				
				document.write('Difference: ' + diff + '<br>');
				
				if (Math.abs(diff) > 3 ) {
					document.write('SYNC ERROR');
				}
		}
		init();

	</script>	
  </head>

  <body>
  </body>
</html>	
`