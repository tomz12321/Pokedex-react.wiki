27/02/201 Self-learned Credit card

### Usage
* npm install --save react-native-credit-card
* In your react native script add these lines

`import CreditCard from 'react-native-credit-card';`


    <CreditCard 

    type={this.state.type}

    imageFront={require('./images/card-front.png')}

    imageBack={require('./images/card-back.png')}

    shiny={false}

    bar={false}

    focused={this.state.focused}

    number={this.state.number}

    name={this.state.name}

    expiry={this.state.expiry}

    cvc={this.state.cvc}/>

### Available props
* cvc: number(max 4 characters, will cut the rest)(The "/" will be automatically added)
* name: string (max 2 lines)
* number: credit card number(max 16 characters, will cut the rest)
* expiry: number(max 4 characters, will cut the rest)
* imageFront: image(image file for the card front card background -- with require)
* imageBack: image(image file for the card back card background -- with require)
* shiny: boolean(show sticker)
* bar: boolean(show bar on the back)
* focused: one of the above fields
    * type
    * name
    * number
    * expiry
    * cvc (Upon focusing cvc, the form will be rotated until this is changed.)
    * null
* type: Available in case you need to explicitly specify the card type. 

In most cases this will be inferred for you as the user fills the form, so you won't need to use it. One of the following:

* dankort
* discover
* mastercard
* visa
* amex

### Todo
* Automated test
* More credit card type variations

