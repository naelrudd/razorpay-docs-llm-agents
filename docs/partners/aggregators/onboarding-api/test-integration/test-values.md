> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Test Values

> Know about the Onboarding APIs test values and the outcome each one triggers.

Available in
🇮🇳 India

This page lists every test value and what it triggers. Each value works only in test mode, and only exactly as written. Start from a test business so names match across checks. Use the failure values to reach a specific outcome.

> [!WARNING]
>
> **Watch Out!**
>
> Test values are case-sensitive. `PERSONALPANFRONT.jpg` works, but `personalpanfront.jpg` fails as an unknown value. An unlisted value fails as if the registry or bank were down, so a typo looks like an outage.

## 1. Test Businesses

Each test business holds values that belong together, so the name checks match. Every bank account uses the Indian Financial System Code (IFSC) `HDFC0123456`.

The table below lists the test business for each business type:

| Business type | Test business | Key values | After submission | Page |
| - | - | - | - | - |
| Individual | A: `Rzp Test QA Merchant` | PAN `ABCPD1234A`, bank `1234567890` | `activated` | [Individual](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/individual.md) |
| Individual | B: `Rzp Test QA Merchant` | PAN `ABCPD7891B`, bank `1234567890` | `edd_pending`, then video KYC | [Individual](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/individual.md) |
| Individual | C: `Rohan Kulkarni` | PAN `ROHPK5163M`, bank `5566770004` | `activated` | [Individual](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/individual.md) |
| Individual | D: `Zoya Qureshi` | PAN `ZOYPQ7428D`, bank `5566770005` | `edd_pending`, then video KYC | [Individual](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/individual.md) |
| Proprietorship | A: `SUNRISE ENTERPRISES` | PAN `ABCPD7890A`, Goods and Services Tax Identification Number (GSTIN) `27ABCPD7890A1Z5`, Udyam `UDYAM-MH-19-0007890`, bank `210045678917` | `activated` | [Proprietorship](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/proprietorship.md) |
| Proprietorship | B: `Bluebell Home Decor` | PAN `AANPI2846K`, GSTIN `29AANPI2846K1ZV`, Udyam `UDYAM-KA-03-0042317`, bank `5566770002` | `activated` | [Proprietorship](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/proprietorship.md) |
| Private limited | `Meridian Foods Private Limited` | PAN `MERCM3412F`, Corporate Identification Number (CIN) `U15400KA2017PTC104652`, signatory PAN `AANPI2846K`, bank `5566770003` | `activated` | [Private Limited](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/private-limited.md) |
| Public limited | `NEXGEN VENTURES PUBLIC LIMITED` | PAN `ABCCD1246M`, CIN `U67190TN2014PLC096989`, signatory PAN `ABCPD1234A`, bank `210045678907` | `activated` | [Public Limited](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/public-limited.md) |
| Section 8 company | Business PAN `ABCCD1260N` | Bank `000000000001`, CIN `U85300KA2019NPL123456` and date of incorporation `2019-04-15`. Authorised person PAN `ABCPD1234A`. | `activated` | [Other Business Types](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/other-business-types.md) |
| Limited Liability Partnership (LLP) | Business PAN `DHKFP3456L` | Bank `210045678901` and certificate of incorporation `COI_DHKFP3456L.pdf`. Authorised person PAN `ABCPD1234A`. | `activated` | [Other Business Types](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/other-business-types.md) |
| Partnership | Business PAN `DEFFT7777G` | Bank `210045678903`. Authorised person PAN `ABCPD1234A`. | `activated` | [Other Business Types](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/other-business-types.md) |
| Trust | Business PAN `MNOTW1234J` | Bank `210045678905`. Authorised person PAN `ABCPD1234A`. | `activated` | [Other Business Types](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/other-business-types.md) |
| Society | Business PAN `ABCAD1239F` | Bank `210045678908`. Authorised person PAN `ABCPD1234A`. | `activated` | [Other Business Types](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/other-business-types.md) |
| Hindu Undivided Family (HUF) | Business PAN `ABCHD1234A` | Bank `000000000001`. Authorised person PAN `ABCPD1234A`. | `activated` | [Other Business Types](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/other-business-types.md) |
| Government | Business PAN `ABCGD1234A` | Bank `000000000001`. Authorised person PAN `ABCPD1234A`. | `activated` | [Other Business Types](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/other-business-types.md) |
| Judicial person | Business PAN `ABCJD1234A` | Bank `000000000001`. Authorised person PAN `ABCPD1234A`. | `activated` | [Other Business Types](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/other-business-types.md) |
| Local authority | Business PAN `ABCLD1234A` | Bank `000000000001`. Authorised person PAN `ABCPD1234A`. | `activated` | [Other Business Types](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/other-business-types.md) |

## 2. Values Every Account Uses

The table below lists the values that every business type uses:

| What | Send |
| - | - |
| Phone and email codes | `000007` as `phone_otp` and `email_otp`, after the send actions. Any other 6 digits is a wrong code: a `200`, with the code still due. |
| Central KYC Records Registry (CKYC) code | Any 6 digits other than `000000` as `individual_ckyc.otp`, with the `request_id` from `send_ckyc_otp` as `individual_ckyc.request_id`. `000000` is a wrong code. |
| CKYC mobile | `+919845098450` in `metadata.ckyc_mobile` when you run `send_ckyc_otp`. Alternatively, leave it out to use the mobile number on the CKYC record. |
| IFSC | `HDFC0123456`, or any IFSC in the right format. |
| Business-model questions | Any of each question's `options`. |
| Terms of service | Any `ip` and `device_fingerprint_id`, such as `203.0.113.42` and `df_9Hq4Lt2Vb5Ks8Zp`. |

Send the website with the Merchant Category Code (MCC) that matches it. A mismatched pair raises the `category_mismatch` review reason.

The table below lists the test websites and their matching MCCs:

| Website | MCC that matches | Category |
| - | - | - |
| `https://curlec.com` | `5732` | Computer equipment (`computers_peripheral_equipment_software`) |
| `https://github.com/razorpay` | `5817` | Software as a service |
| `https://visarewards.poshvine.com` | `5399` | Gift cards and vouchers |

## 3. After Submission

Most products are `activated` in the submission response. To pick another outcome, send one of these outcome accounts as the settlement bank account. Each verifies whatever the holder's name, so it works with every business type.

The table below lists the outcome accounts:

| Settlement account | Outcome | Use it to test |
| - | - | - |
| `000000000001` | `activated` in the submission response. | The default outcome, for a business type with no matching test account. |
| `000000000002` | `under_review` in the response, then `rejected` about 5 sec later. | A rejection, for any business type. |
| `000000000003` | `under_review` in the response, then `needs_clarification` about 5 sec later, flagging the bank account. | Needs clarification. Once answered and resubmitted, the product is `activated`. |
| `000000000004` | `edd_pending` in the response, with video KYC due even with a CKYC record. | Video KYC, for every type whose requirements list it: every type except HUF, government, judicial person and local authority. |
| `000000000005` | The bank check is `deferred`. The response is `under_review`, held for 5 min, then `activated`. | A deferred check, and a review that takes a while. |
| `000000000006` | `activated` in the response, then `suspended` about 60 sec later. `status_reason.code` is `website_review_failed`, and the website is due again. | A suspension after activation. Send `https://curlec.com` and the product is `activated` again. |
| `000000000007` | `activated` in the response. About 60 sec later the sub-merchant withdraws your access. | `account.consent.withdrawn`, and `403 consent_withdrawn` on every later call. |

Registered business types also pick an outcome through the business name. A person without a CKYC record is asked for video KYC.

The table below lists the other values that pick an outcome:

| Send | Outcome | Applies to |
| - | - | - |
| `business_name` ending `_REJECT`. | `under_review`, then `rejected` about 5 sec later. | Registered business types. |
| `business_name` ending `_EDD`. | `edd_pending` in the response, with video KYC due. | Registered business types. |
| `skip_ckyc`, or a person without a CKYC record such as PAN `ABCPD7891B`. | `edd_pending` in the response, with video KYC due. | Individual, proprietorship, private limited, public limited and Section 8 company. |

Each value below flags its review point after submission, so the product moves to `needs_clarification`.

The table below lists the review reasons and the test value that raises each one:

| Review reason | Test value |
| - | - |
| `bank_account_ownership_unconfirmed` | Settlement account `000000000003` |
| `category_mismatch` | An MCC that does not match the website, such as `https://curlec.com` with MCC `5399` |
| `website_no_products` | Website `https://www.kc-no-products.com` |
| `website_policies_missing` | Website `https://www.kc-no-policies.com` |
| `business_proof_unclear` | A business proof file named `UNCLEAR_` plus the PAN, such as `UNCLEAR_AANPI2846K.pdf` |
| `address_proof_unclear` | An Aadhaar front named `AADHAARUNCLEARFRONT.jpg` |

## 4. Hosted Test Pages

The link that a video KYC, DigiLocker or ₹1 UPI action returns opens a hosted test page. Pick the outcome with a button.

The table below lists each hosted test page button and what it does:

| Action | Button | What happens |
| - | - | - |
| `create_video_kyc_link` | **Approved** | `under_review`, then `activated` about 5 sec later |
| `create_video_kyc_link` | **Rejected** | `under_review`, then `rejected` about 5 sec later |
| `create_video_kyc_link` | **Unable to verify** | The product stays `edd_pending` and `create_video_kyc_link` stays due. Run it again for a new call. |
| `create_video_kyc_link` | **Expire the link** | `create_video_kyc_link` stays due. Run it again for a new link. |
| `create_aadhaar_digilocker_link` | **Share Aadhaar** | `proof_of_address_for_individual` clears. The Aadhaar comes back in `documents` with `metadata.source: digilocker`. |
| `create_aadhaar_digilocker_link` | **Decline** | `proof_of_address_for_individual` stays due, with the action and the document uploads. Run the action again, or upload a document. |
| `create_aadhaar_digilocker_link` | **Expire the link** | `create_aadhaar_digilocker_link` stays due. Run it again for a new link. |
| `create_upi_link` | **Pay ₹1** | `bank_account` clears, and the settlement account is `verified`. |
| `create_upi_link` | **Pay from another person's account** | `bank_account` stays due. Run `create_upi_link` again, or send the account. |
| `create_upi_link` | **Expire the link** | `create_upi_link` stays due. Run it again for a new link. |

## 5. Failure Values by Check

Each value fails its check in a specific way. The check's element comes back with `verification.status: rejected` and the code below. Its requirement is due again.

The table below lists the failure values for each check:

| Check | Value | Code | What happens |
| - | - | - | - |
| PAN | `ABCPD1234K` | `pan_not_found` | The PAN is invalid. |
| PAN | `ABCPD1234C` | `pan_not_found` | No record exists for the PAN. |
| PAN | `ABCPD1234D` | `pan_check_unavailable` | The registry errored, but the PAN is fine. |
| PAN | `ABCPD1234M` | `promoter_underage` | The PAN holder is under 18. |
| Business PAN | `ABCCD1234B` | `pan_not_found` | The business PAN is invalid. |
| Business PAN | `ABCCD1234C` | `pan_not_found` | No record exists for the business PAN. |
| Business PAN | `ABCCD1234D` | `pan_check_unavailable` | The registry errored, but the PAN is fine. |
| Business PAN (LLP or partnership) | `ABCFD1234B` | `pan_not_found` | The business PAN fails its check. |
| Business PAN (trust) | `ABCTD1234B` | `pan_not_found` | The business PAN fails its check. |
| Business PAN (society) | `ABCAD1234B` | `pan_not_found` | The business PAN fails its check. |
| Business PAN (HUF) | `ABCHD1234B` | `pan_not_found` | The business PAN fails its check. |
| Business PAN (government) | `ABCGD1234B` | `pan_not_found` | The business PAN fails its check. |
| Business PAN (judicial person) | `ABCJD1234B` | `pan_not_found` | The business PAN fails its check. |
| Business PAN (local authority) | `ABCLD1234B` | `pan_not_found` | The business PAN fails its check. |
| Signatory | Name `Rohan Kulkarni` with PAN `AANPI2846K` | `pan_name_mismatch` | The PAN holder is not the named signatory. |
| PAN card | `PERSONALPANMISMATCHFRONT.jpg` | `pan_card_mismatch` | The card reads `ABCPD1234Z`, not the PAN sent. |
| PAN card | `PERSONALPANNAMEMISMATCHFRONT.jpg` | `pan_card_name_mismatch` | The card carries another name. |
| PAN card | `PERSONALPANUNREADABLEFRONT.jpg` | `pan_card_name_unreadable` | No name or number is readable on the card. |
| PAN card | `WRONGFRONT.jpg` | `not_a_pan_card` | The file is not a PAN card. |
| Proof of address | `AADHARMISMATCHFRONT.jpg` | `poa_name_mismatch` | The Aadhaar is in another name. |
| Proof of address | `AADHAARUNREADABLEFRONT.jpg` | `poa_unreadable` | The Aadhaar is unreadable. |
| CKYC record | PAN `ABCPD1234X`, then any code other than `000000` | `ckyc_unavailable` | The record cannot be downloaded. |
| CKYC code | PAN `AICPD1234U`, then any code other than `000000` | `otp_expired` | The code has expired. |
| CKYC code | PAN `ABCPD1234A`, then code `000000` | `otp_invalid` | The code does not match the one sent. |
| Bank account | `2100000011` | `bank_name_mismatch` | The holder's name does not match. |
| Bank account | `2100000012` | `bank_name_mismatch` | The holder's name is close but under the match threshold. |
| Bank account | `2100000040` | `bank_details_incorrect` | The IFSC is invalid. |
| Bank account | `1234567892` | `bank_account_unusable` | The account is closed. |
| Bank account | `2100000005` | `bank_account_unusable` | The account is frozen. |
| Bank account | `2100000006` | `bank_account_unusable` | A Non-Resident External (NRE) account cannot receive settlements. |
| Bank account | `2100000039` | `bank_check_unavailable` | The bank was unreachable, but the account is fine. |
| Bank account | `2100000031` | `bank_not_verified` | The bank declined without a reason. |
| GSTIN | `27ABCPD7892C1Z5` | `gstin_name_mismatch` | The GSTIN belongs to another business. |
| GSTIN | `07AADCB1234M1ZX` | `gstin_not_found` | The Goods and Services Tax (GST) registry has no such GSTIN. |
| Udyam number | `UDYAM-MH-19-0005005` | `udyam_name_mismatch` | The Udyam name does not match the business. |
| Udyam number | `UDYAM-MH-19-0004750` | `udyam_not_found` | The Udyam number is invalid. |
| Website | `https://www.kc-not-found.com` | `website_unreachable` | The check fails a few seconds after the response. Fetch the account to see it. |

The CKYC action has its own failure values. These fail the action rather than a check.

The table below lists the failure values for the CKYC action:

| Check | Value | Result | What happens |
| - | - | - | - |
| CKYC code | PAN `ABCPD1234W`, then `send_ckyc_otp` | `503 provider_unavailable` | The registry does not answer. This is an API error, not a failed check. |
| CKYC code | PAN `ABCPD1234L`, then `send_ckyc_otp` | `status: failed` | The action answers `200` with `status: failed` and an `error`. `ckyc_fetch` stays due. |
| CKYC mobile | `metadata.ckyc_mobile` set to `+919812345678` on `send_ckyc_otp` | `status: failed` | The number is not the mobile number on the CKYC record. The action answers `200` with `status: failed`, and `ckyc_fetch` stays due. |

## 6. Test Files

Use any small, valid PDF, JPEG or PNG, renamed to a file name below. The file name is case-sensitive, and the extension is ignored. Know more about [uploading test files](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/documents.md).

The table below lists the test files and what each one triggers:

| File name | Use it for | Outcome |
| - | - | - |
| `PERSONALPANFRONT.jpg` | PAN card | Reads PAN `ABCPD1234A` with the name `Rzp Test QA Merchant`. It is `verified` when that is the PAN sent. |
| `PERSONALPANNAMEMISMATCHFRONT.jpg` | PAN card | Reads PAN `ABCPD1234A` with another name. It is `rejected` with `pan_card_name_mismatch`. |
| `PERSONALPANMISMATCHFRONT.jpg` | PAN card | Reads PAN `ABCPD1234Z`. It is `rejected` with `pan_card_mismatch`. |
| `PERSONALPANUNREADABLEFRONT.jpg` | PAN card | No name or number is readable. It is `rejected` with `pan_card_name_unreadable`. |
| `WRONGFRONT.jpg` | PAN card | Not a PAN card. It is `rejected` with `not_a_pan_card`. |
| `AADHAARCKYCCOMPLETE.jpg` | Proof of address | A complete Aadhaar, front and back, for `Rzp Test QA Merchant`. |
| `AADHARMISMATCHFRONT.jpg` | Proof of address | An Aadhaar in another name. It is `rejected` with `poa_name_mismatch`. |
| `AADHAARUNREADABLEFRONT.jpg` | Proof of address | An unreadable Aadhaar. It is `rejected` with `poa_unreadable`. |
| `AADHAARUNCLEARFRONT.jpg` | Proof of address | Raises the `address_proof_unclear` review reason after submission. |
| `AADHARFRONT_` or `AADHARBACK_` plus the PAN, such as `AADHARFRONT_ROHPK5163M.jpg` | Proof of address for a test business | The holder's Aadhaar, front and back. Files exist for `ROHPK5163M`, `ZOYPQ7428D` and `AANPI2846K`. |
| `BUSINESS_PAN_` plus the business PAN, such as `BUSINESS_PAN_MERCM3412F.pdf` | Business PAN card | The company's PAN card. Files exist for `MERCM3412F` and `ABCCD1246M`. |
| `COI_` plus the business PAN, such as `COI_MERCM3412F.pdf` | Certificate of incorporation | Used in place of the CIN. Files exist for `MERCM3412F`, `ABCCD1246M` and `DHKFP3456L`. |
| `GST_`, `REG_` or `SHOP_` plus the PAN, such as `GST_AANPI2846K.pdf` | Proprietorship proof of business | A GST, Udyam or shop establishment certificate. `GST_ABCPD7890A.pdf` exists for Proprietorship A, and all 3 exist for `AANPI2846K`. |
| `UNCLEAR_` plus the PAN, such as `UNCLEAR_AANPI2846K.pdf` | Proof of business | Raises the `business_proof_unclear` review reason after submission. |

### Related Information

* [Test Your Integration](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration)
* [Individual](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/individual.md)
* [Proprietorship](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/proprietorship.md)
* [Private Limited](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/private-limited.md)
* [Public Limited](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/public-limited.md)
* [Other Business Types](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/other-business-types.md)
* [Error Index](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/error-index.md)
* [Create an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/create-account.md)
* [Documents](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/documents.md)
* [Actions](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/actions.md)
* [Terms and Submission](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/terms-and-submission.md)
