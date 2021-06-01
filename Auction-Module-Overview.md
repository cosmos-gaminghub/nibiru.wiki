# Auction Module

## Requirements
- [NFT module](https://github.com/irisnet/irismod/tree/master/modules/nft)

## NFT market for Cosmos Gaming Hub
Final Image Ex: https://opensea.io/   

## Functions
- fix price order and royalty (implemented in affondra)
  - CreateItemMsg
  ```go
  type MsgCreateItem struct {
	ID          string
	Creator     sdk.AccAddress `json:"creator" yaml:"creator"`
	Denom       string         `json:"denom" yaml:"denom"`
	NftId       string         `json:"nftId" yaml:"nftId"`
	Price       sdk.Coin       `json:"price" yaml:"price"`
	Affiliate   sdk.Coin       `json:"affiliate" yaml:"affiliate"`
	Description string         `json:"description" yaml:"description"`
	InSale      bool           `json:"inSale" yaml:"inSale"`
  }
  ```
  - BuyItemMsg
  ```go
  type MsgBuyItem struct {
	ID           string         `json:"id" yaml:"id"`
	Receiver     sdk.AccAddress `json:"receiver" yaml:"receiver"`
	IntroducedBy sdk.AccAddress `json:"introduced_by" yaml:"introduced_by"`
  }
  ```
If someone buy an item in a market, then the person should pay for the royalty as a market fee.    

- Vickrey auction 
  - StartAuction
  ```go
  type StartAuctionMsg struct {
	ID          string
	Creator     sdk.AccAddress 
	Denom       string         
	NftId       string        
	MinPrice       sdk.Coin     
	Affiliate   sdk.Coin       
	Description string       
  }
  ```
- offer

### Tx
- 
### Query
- 
