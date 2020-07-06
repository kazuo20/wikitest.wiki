# Page 2

This page links to [home](https://github.com/kazuo20/wikitest/wiki)

 `1. // Modify this variable to include your AWS Secret Access Key`
 `2. key = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY";`
 `3.             `
 `4. // Modify this variable to refer to the AWS Region that you want to use to send email.`
 `5. region = "us-west-2";`
 `6.             `
 `7. // The values of the following variables should always stay the same.`
 `8. date = "11111111";`
 `9. service = "ses";`
`10. terminal = "aws4_request";`
`11. message = "SendRawEmail";`
`12. versionInBytes = 0x04;`
`13. `
`14. kDate = HmacSha256(date, "AWS4" + key);`
`15. kRegion = HmacSha256(region, kDate);`
`16. kService = HmacSha256(service, kRegion);`
`17. kTerminal = HmacSha256(terminal, kService);`
`18. kMessage = HmacSha256(message, kTerminal);`
`19. signatureAndVersion = Concatenate(versionInBytes, kMessage);`
`20. smtpPassword = Base64(signatureAndVersion);`