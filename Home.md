Although .NET developers can fetch System.IdentityModel.Tokens.Jwt using the NuGet Package Manager, it's a relatively straightforward task to develop an application for generating tokens using Newtonsoft.Json and System.Security.Cryptography.

Defining the token header fields:
<code>
            TokenHeader tokenHeader = new TokenHeader();
            tokenHeader.alg = "HS256";
            tokenHeader.typ = "JWT";
</code>


Defining the token payload:

            TokenPayload tokenPayload = new TokenPayload();
            tokenPayload.sub = txtTokenSubject.Text;
            tokenPayload.name = txtName.Text;
            tokenPayload.admin = cmbIsAdmin.Text;



Converting the fields to JSON format:

            string headerString = JsonConvert.SerializeObject(tokenHeader);
            string payloadString = JsonConvert.SerializeObject(tokenPayload);


            string encodedHeaderString = ConvertHeaderToJson(headerString);
            string encodedPayloadString = ConvertPayloadToJson(payloadString);


Generating the signature field:

            string message = encodedHeaderString + "." + encodedPayloadString;
            System.Text.ASCIIEncoding encoding = new System.Text.ASCIIEncoding();
            byte[] keyByte = encoding.GetBytes(myKey);

            HMACSHA256 hmacsha256 = new HMACSHA256(keyByte);

            byte[] messageBytes = encoding.GetBytes(message);
            byte[] hashmessage = hmacsha256.ComputeHash(messageBytes);
            string hashAsString = BitConverter.ToString(hashmessage);
            
            // Convert the hash signature to Base64 string
            byte[] signatureStringAsBytes = Encoding.ASCII.GetBytes(hashAsString);
            string encodedSignature = Convert.ToBase64String(signatureStringAsBytes);
            return encodedSignature;