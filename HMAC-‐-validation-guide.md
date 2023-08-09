

# HMAC Validator Integration Guide

Secure your API integrations with HMAC (Hash-based Message Authentication Code) to ensure data integrity and verify the data source's authenticity.

## Table of Contents

- \[Introduction](#introduction)
- \[Prerequisites](#prerequisites)
- \[HMAC Overview](#hmac-overview)
- \[Java Implementation](#java-implementation)
- \[JavaScript Implementation](#javascript-implementation)
- \[Important Notes](#important-notes)
- \[Conclusion](#conclusion)

## Introduction

When integrating with our API, we use HMAC to ensure the authenticity and integrity of messages. This guide will help you create an HMAC validator for both Java and JavaScript environments.

## Prerequisites

- Access to a secret key, provided by us or agreed upon between both parties.

## HMAC Overview

HMAC involves a cryptographic hash function and a secret key. It ensures that the received message has not been altered.

## Java Implementation

#### **1. Import Necessary Packages**:

      import javax.crypto.Mac;
      import javax.crypto.spec.SecretKeySpec;
      import java.nio.charset.StandardCharsets;
      import java.security.InvalidKeyException;
      import java.security.NoSuchAlgorithmException;
      import java.util.Base64;

#### **2. HmacValidator Utility**:

    public class HmacValidator {
       private static final String HMAC_SHA256_ALGORITHM = "HmacSHA256";

       public static boolean isValid(String providedHmac, String payload, String secret) {
           try {
               String calculatedHmac = calculateHmac(payload, secret);
               return calculatedHmac.equals(providedHmac);
           } catch (Exception ex) {
               throw new RuntimeException("Failed to validate HMAC", ex);
           }
       }

       public static String calculateHmac(String data, String secret) throws NoSuchAlgorithmException, InvalidKeyException {
           SecretKeySpec signingKey = new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), HMAC_SHA256_ALGORITHM);
           Mac mac = Mac.getInstance(HMAC_SHA256_ALGORITHM);
           mac.init(signingKey);
           byte[] rawHmac = mac.doFinal(data.getBytes(StandardCharsets.UTF_8));
           return Base64.getEncoder().encodeToString(rawHmac);
       }
    }

## JavaScript Implementation

#### **1. Import the \`crypto\` module**:


    const crypto = require('crypto');


#### **2. HmacValidator Utility**:


    class HmacValidator {

         static calculateHmac(data, secret) {
            const hmac = crypto.createHmac('sha256', secret);
            hmac.update(data);
            return hmac.digest('base64');
         }

          static isValid(providedHmac, payload, secret) {
              const calculatedHmac = this.calculateHmac(payload, secret);
              return providedHmac === calculatedHmac;
          }
    }

## Important Notes

- **Confidentiality**: Always keep your secret key private.
- **Secure Transmission**: Ensure your data and HMAC are sent over a secure channel, like HTTPS.
- **Exceptions**: Handle potential exceptions that may occur due to invalid keys or unsupported algorithms.

## Conclusion

By following this guide, you can easily integrate HMAC validation into your applications, ensuring data authenticity and integrity when interfacing with our API or other secured endpoints. If you have further questions, please reach out to our support team.
