<img src="images/icon.png" alt="" width="72">

# rsL Reformulation Console: free early build

Test recipe changes on screen before you pay for production trials. The console estimates a product's Nutri-Mark grade from its recipe, shows what costs it the most points, and suggests changes towards the grade you want. It is made for small and medium enterprises and start-ups.

**[Download for Windows](downloads/rsL-Reformulation-Console-2.3.0-build20261223.3-win-x64-setup.exe?raw=true)** (2.3.0, build 20261223.3) · **[Read the user guide and FAQ (PDF)](docs/rsL-Reformulation-Console-2.3.0-User-Guide-and-FAQ.pdf)**

## Please read first

- **It is an estimate.** The console does not replace laboratory analysis. Have the finished product analysed by a competent, licensed laboratory before you declare nutrition values, a grade or a claim.
- **It is not an official tool.** The developer is not affiliated with the Abu Dhabi Quality and Conformity Council (QCC), which runs Nutri-Mark, or with any other agency, regulator or laboratory. None of them has reviewed or endorsed it.
- **It does not grant a grade.** Calculate the final grade with QCC's official tool and register the product with QCC. Start at [QCC's official documents and tools](https://www.qcc.gov.ae/Nutri-Mark/Official-Documents-and-Tools).

## Which file to download

| File | Use it for |
|---|---|
| [Setup file (.exe)](downloads/rsL-Reformulation-Console-2.3.0-build20261223.3-win-x64-setup.exe?raw=true) | Your own Windows PC. No administrator rights needed. |
| [Installer package (.msi)](downloads/rsL-Reformulation-Console-2.3.0-build20261223.3-win-x64.msi?raw=true) | Windows installation by an IT department. |

The installers are not code-signed yet, so Windows may show "Windows protected your PC". Only continue if you downloaded the file from this page: choose **More info**, then **Run anyway**. Use [SHA256SUMS.txt](downloads/SHA256SUMS.txt) to check that your download is unchanged.

## New in 2.3.0

- **Realistic changes for bakery recipes.** Each change now has levels and a limit for the product type. The limits are starting points from research abstracts and judgement, not a standard, so your own trials decide.
- **Up to three paths to the target grade:** the cheapest, the one with the fewest changes and the one with the safest margin, each with an estimated chance of reaching the grade.
- **Corrected since 2.1.4:** pure oils and fats are now graded, a recipe that is not physically possible gets no grade, drinks use one named basis, and the search no longer misses paths that reach the target.
- **Finished projects:** export a report or press **Mark as finished** to mark a project as finished. This matters after the free period, as explained below.

If you have 2.1.4, please update. Recipes saved in 2.1.4 open in 2.3.0 with the earlier change cards. Some results can differ from 2.1.4 because of the corrections.

## Your data

The console works offline. Recipes stay on your device. Uninstalling the app or clearing its data may delete them, so use **Download JSON** to keep a copy.

## Free use and licence

Everything works free until the end of 31 March 2027, Riyadh time. From 1 April 2027, without a licence:

| Your project | What still works |
|---|---|
| Finished | Opens, calculates, tests changes and exports. You can update prices. Changing its ingredients or quantities needs a licence. |
| Made with a version before 2.3.0 | The same as a finished project. |
| Unfinished | Can be read and saved as a JSON file. Changes, paths, reports and CSV need a licence. |
| New | Needs a licence. |

Nothing is deleted. Screens and new reports carry a "free usage due" watermark until a licence is entered.

This is proprietary software by rsLozano. The source code is not published here. Open-source components are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Help

Report a mistake or ask about a licence: [rslozano@gmail.com](mailto:rslozano@gmail.com). Please do not post recipes or laboratory reports in public issues.

Nutri-Mark is a mark of the Abu Dhabi Quality and Conformity Council. Nutri-Score is a registered trademark of Santé publique France. The developer is not affiliated with, endorsed by or certified by either body.
