# Caesar-Cipher
Encrypt and decrypt words by a certain value as well as into a random letter every 2 letters.
This is a Javascript file

const alphabet = `abcdefghijklmnopqrstuvwxyz`;

//encrpyts the letters
function encryptLetter(letter, shiftValue) 
{
  const startLetter = letter.toLowerCase();
  const startIndex = alphabet.indexOf(startLetter);
  const newIndex = (startIndex + shiftValue) % alphabet.length;
  return alphabet[newIndex];
}

// Gives random letter
function randomLetter() 
{
  const randomIndex = Math.floor(Math.random() * alphabet.length);
  return alphabet[randomIndex];
}

// Encrypts entire message
function encrypt(message, shiftValue) 
{
  let encryptedMessage = '';
  let letterNumber = 0;
  for (let i = 0; i < message.length; i++) 
  {
    {
//Adds random letter
      if (letterNumber === 2) 
    {
      encryptedMessage += randomLetter();
      letterNumber = 0;
    }
    encryptedMessage += encryptLetter(message[i], shiftValue);
    letterNumber++;
    }
  }
  return encryptedMessage;
}

// Dcrypts the letters
function decryptLetter(letter, shift) 
{
  const startIndex = letter.toLowerCase();
  const index = alphabet.indexOf(startIndex);
  const rawIndex = index - shift;
  const newIndex = ((rawIndex % alphabet.length) + alphabet.length) % alphabet.length;
  return alphabet[newIndex];
}
// Decrypts the entire message
function decrypt(message, shiftValue)
{
  let decryptedMessage = "";
  let letterNumber = 0;
  for (let i = 0; i < message.length; i++)
  {
//Removes random letter
          if (letterNumber === 2) 
    {
      letterNumber = 0;
    } else {
    decryptedMessage += decryptLetter(message[i], shiftValue);
    letterNumber++;
    }
  }
  return decryptedMessage;
}
