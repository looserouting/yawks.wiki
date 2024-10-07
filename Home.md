Welcome to the yawks wiki!

        // Construct new email data with original headers (excluding Content-Type) and decrypted body
        let newEmailData = '';
        for (const [key, value] of parsed.headers) {
            if (key.toLowerCase() !== 'content-type') {
                newEmailData += `${key}: ${value}\r\n`;
            }
        }
        newEmailData += `\r\n${decryptedBody}`;