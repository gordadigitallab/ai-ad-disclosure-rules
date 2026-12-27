# AI model disclosure rules for fashion ads

Two tables. The first lists the rules that ask for a label when an ad or image contains AI-generated people or AI-changed products: New York, Pennsylvania, California and the European Union. The second shows how Google, Meta, Amazon, TikTok and Zalando handle an AI label: as a setting, on the picture, or inside the file. Every row links to the official page. After them come our own tests of what Shopify and WooCommerce do to the mark inside the file.

The rules were last read on December 27, 2026. This is general information, not legal advice.

## The laws

| Place | Law | Applies from | Covers | Asks for |
|---|---|---|---|---|
| New York | [General Business Law § 396-b](https://www.nysenate.gov/legislation/laws/GBS/396-B) | June 9, 2026 | Ads with a synthetic performer, when the business behind the ad knows it. Audio-only ads and pure translation are left out. Expressive works have their own exception. | A conspicuous disclosure in the ad. No exact words are set. |
| Pennsylvania | [Act 99 of 2026](https://www.palegis.us/WU01/LI/LI/US/HTM/2026/0/0099..HTM) | December 21, 2026 | Ads where content made or significantly changed by AI gives a false idea of the nature, origin or authenticity of the goods or services. Text alone, parody and evident fiction are left out. | A clear and conspicuous disclosure whenever the AI content is first shown, in the same medium and, where technically possible, hard to remove. |
| California | [SB 1050, Business and Professions Code § 17610](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB1050) | January 1, 2027 | Ads that prominently include a synthetic performer, either a digital figure or a voice. The law describes an ad as an audio, video or audiovisual message, “digital communication, or other representation”. There are exceptions for expressive works and for AI used only for translation or accessibility features. | A clear and conspicuous disclosure in words close to the law's own. |
| European Union | [AI Act, Article 50(4)](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50) | August 2, 2026 | Image, audio or video that counts as a deep fake: made or changed by AI, and people would wrongly take it for real. It isn't limited to ads. | A disclosure at the latest when people first see or hear it. No exact words are set. |

The same data is in [rules.csv](rules.csv).

## How ad platforms and shops handle the AI label

Four ad platforms now have their own setting that shows a label on the ad. Google and Meta say they also label some images themselves. For an image made outside their tools, switch the label on yourself and don't count on them to notice. A studio or agency can put the tag in the file, but not press the button in someone else's account.

| Where the image goes | Label people can see | Mark inside the file |
|---|---|---|
| Google Shopping and Google Ads | Setting: Manage AI label, in [Merchant Center](https://support.google.com/merchants/answer/17231950) and [Google Ads](https://support.google.com/google-ads/answer/17140115). The label then shows on ads aimed at the EU, India, South Korea, Türkiye, Vietnam, California, New York and Pennsylvania. Your own AI label on the image is [allowed since July 2026](https://support.google.com/adspolicy/answer/17257106), on product images too. [Other added text](https://support.google.com/merchants/answer/12158684) still gets them disapproved. Google may also label an image itself in some cases, and says a label "might impact whether this content appears on some experiences". | [Required](https://support.google.com/merchants/answer/14743464) in product images made with generative AI, for example the IPTC DigitalSourceType value `trainedAlgorithmicMedia`. |
| Facebook and Instagram ads | [Meta says](https://www.facebook.com/business/help/1010479435004531) you may be able to declare AI use in the European region, California, New York, India, Taiwan and South Korea. The label then shows next to the word Ad or Sponsored. Otherwise Meta adds its own when it detects AI, in most cases inside the ad's menu. | Meta looks for markers such as C2PA. [Since June 1, 2026](https://about.fb.com/news/2025/02/gen-ai-transparency-metas-ads-products/) that includes images made with other companies' AI tools. |
| Facebook, Instagram and Threads posts | [Required](https://transparency.meta.com/en-gb/enforcement/taking-action/transparency-for-ai-generated-media/) for photorealistic images and video made or materially edited with AI. On Instagram, turn on ["Add AI label"](https://help.instagram.com/761121959519495) while you create the post. If Meta has already added its own label from the file's metadata, you don't have to. Once Meta detects a post without it, the post no longer appears in Explore, Reels suggestions or Feed recommendations. Accounts that regularly feature an AI-generated person need [a label on the profile or Page](https://help.instagram.com/1555776438852001) as well. | Meta names C2PA and IPTC here. When it finds such metadata, it can add the label itself. |
| Amazon ads | [Option](https://advertising.amazon.com/help/GZZX6RJVMWBVBB6W) when you upload the asset: "Asset includes any AI-generated fictitious person or voice that a customer might think is a real person." Amazon then shows a disclosure in New York and California where it's required. Ads served by a third party need the disclosure in the creative. | Not mentioned on the page we read. |
| Amazon listings | Amazon says it will add its own indicator where applicable. [Amazon staff](https://sellercentral.amazon.com/seller-forums/discussions/t/0149bdb3-2056-42ce-b0bb-9eef94e3d2b8) tell sellers to avoid text on main images. | [Required](https://sellercentral.amazon.com/seller-forums/discussions/t/aa0aee06-aff4-497a-a4b6-9b2ebe06f715) for photorealistic AI-generated people: the keyword `contains-synthetic-performer` in the XMP field `dc:subject`, added before upload. |
| TikTok ads | Switch: ["This ad contains AI-generated content"](https://ads.tiktok.com/help/article/add-disclaimers-to-ads). Copying a campaign resets it. After you submit the ad, you can't change it without changing the image or video. It isn't for Spark ads. A clear caption, watermark or sticker of your own is [accepted too](https://ads.tiktok.com/help/article/tiktok-ads-policy-misleading-and-false-content). Ads with undisclosed AI content are rejected or restricted. | Not mentioned on the pages we read. |
| Zalando, [article images](https://partner.zalando.com/university/article/zalando-image-guidelines) | Not allowed. Images that need a visible label by law aren't accepted either. | Required, as metadata or an invisible watermark. |

Google says on its own page that using its setting doesn't guarantee you comply with the law. For the EU, the European Commission's [guidelines](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems) let you rely on a very large platform's labeling tool for what you post there, as long as the label is clear. The responsibility stays with you. The same guidelines say a business outside the EU can be covered too, and name a post on the open internet as one way an image reaches people there.

The United Kingdom isn't in the first table because it has no AI rule for ads. The ad regulator there, the [ASA](https://www.asa.org.uk/advice-online/use-of-generative-artificial-intelligence-ai.html), says it would be unlikely to ask for an AI disclosure unless leaving it out would materially mislead a consumer.

The same data is in [channels.csv](channels.csv).

## Does Shopify keep the AI tag?

We tested it on December 27, 2026, with a new store and no apps. 11 files went in, 7 of them as product photos, and we downloaded 36 copies.

| What was in the file | Still there after a normal upload |
|---|---|
| IPTC DigitalSourceType, the tag Google requires | 32 of 32 copies |
| `contains-synthetic-performer`, the keyword Amazon requires | 0 of 24 |
| C2PA record, which Meta looks for in ads | 0 of 6 |

Then we cropped two product photos and resized one in Shopify's own media editor. The IPTC tag was gone from all three, in 6 of 6 copies. After "Revert to original" on one of them it was back.

So crop and resize before you upload. For Amazon, use the original file and never a photo saved from the store. Every row is in [shopify-test.csv](shopify-test.csv).

We didn't test apps that compress photos, uploads by CSV or from another program, drawing and AI backgrounds in the editor, or stores with older photos. [Users of Shopify's developer forum](https://community.shopify.dev/t/shopify-cdn-stripping-iptc-metadata-of-images/33886) have reported a lost IPTC tag since May 2026, so check your own store: run `exiftool -s -DigitalSourceType photo.jpg` on the file you uploaded and on the one saved from your live page.

If Cloudflare Images resizes your photos, look at its `metadata` setting. By [Cloudflare's documentation](https://developers.cloudflare.com/images/optimization/features/#metadata) the default discards XMP metadata, and that's where the IPTC tag is stored. `metadata=keep` preserves it. We read this and didn't test it.

## Does WooCommerce keep the AI tag?

We tested it on December 28, 2026, in a clean shop: WordPress 7.2, WooCommerce 11.4.1, the GD image library, the default theme and no other plugins. Each tagged photo went in twice, because WordPress can make the smaller copies in the browser or on the server. Both gave the same result.

| What we read after the upload | IPTC DigitalSourceType |
|---|---|
| Full-size file of a photo with no side over 2560 pixels | Kept. The file was identical to our upload, byte for byte |
| The nine smaller copies of every photo, the ones shoppers see on the page | Gone from 72 of 72 |
| Full-size file of a 3000 × 4000 photo, which WordPress replaces with a 2560-pixel copy | Gone |
| Full-size file after a square crop in WordPress | Gone, and back after "Restore image" |

So crop before you upload and keep the longest side at 2560 pixels or less. Google for WooCommerce, the plugin that sends products to Merchant Center, takes the full-size file. We read that in [its code](https://github.com/woocommerce/google-listings-and-ads/blob/trunk/src/Product/WCProductAdapter.php) and didn't send a product feed. Every row is in [woocommerce-test.csv](woocommerce-test.csv).

We didn't test WebP, servers with the Imagick library, plugins that compress images, a CDN, other themes or imports. By [WordPress's own code](https://github.com/WordPress/wordpress-develop/blob/trunk/src/wp-includes/class-wp-image-editor-imagick.php), Imagick leaves IPTC and XMP data in the smaller copies it makes.

## Wording to start from

- **New York:** "This ad features an AI-generated model."
- **Pennsylvania:** "This ad contains content generated or modified with artificial intelligence."
- **California:** "This performance features a synthetic performer." or "No human performer is depicted."
- **European Union:** "AI-generated image", with the letters AI as the largest part. The voluntary [Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content) describes the design and the place on the image, and the Commission offers [free icons](https://digital-strategy.ec.europa.eu/en/policies/eu-icons-labelling-ai-generated-content).

The California lines are close to the wording in the law. The others are our suggestions.

## Open questions

- **Platform labels in New York and California.** New York asks for a conspicuous disclosure and doesn't define the word. California wants wording close to its own, and Meta's label says "AI info". We found no official page that says a platform's own label is enough.
- **Still images in California.** The law's definition of an ad names audio, video and audiovisual messages, then adds “digital communication, or other representation”. Its definition of the medium speaks of an audio or audiovisual ad. Ask counsel whether a still image is covered.
- **Invented models in the EU.** The European Commission's [guidelines of November 5, 2026](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems) say the person in a deep fake doesn't have to be real. It's enough that they could plausibly exist, so a realistic AI model can count if people would wrongly take the image for authentic. The guidelines also give a product example: an AI image in an ad that misleads people about how the product looks. How they apply to one image still depends on that image.

## Check one ad

The [AI model label checker](https://gordadigitallab.com/ai-model-label-checker/) asks four questions and names the rules to look at. It's free and doesn't save your answers.

## Corrections

If a rule has changed or a row is wrong, open an issue with a link to the law or another official source.

## Who maintains this

[Gorda Digital Lab](https://gordadigitallab.com/), an AI fashion photography studio. We label our own images and needed this table for our work. We aren't lawyers.

## License

The table and text are released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). You can copy them without asking.
