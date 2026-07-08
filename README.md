# TD Visa PDF to CSV Converter

This is a local-only tool for converting TD Cash Back Visa Infinite (And possibly other TD cards) statement PDFs into CSV files.

It creates CSVs with these columns:

- `transaction_date`
- `posting_date`
- `description`
- `amount`

Payments and credits stay negative. Purchases stay positive.

## To get the PDFs from TD:
1. Login to your TD web banking page
2. Click on `Acconts`
3. Click on the `user icon` at the top beside "Logout" 
4. Click on `Statement and Documents`
5. Select an account
6. Click on the desired statement

## Convert One PDF

Open Command Prompt or PowerShell and run:

```powershell
python td_visa_pdf_to_csv.py "TD_CASH_BACK_VISA_INFINITE__CARD_1234_Aug_05-2025.pdf"
```

That writes:

```text
TD_CASH_BACK_VISA_INFINITE__CARD_1234_Aug_05-2025.csv
```

## Convert A Folder Of PDFs

Put older TD Visa PDFs in one folder, then run:

```powershell
python td_visa_pdf_to_csv.py "C:\Users\Username\Downloads\Visa Statements"
```

Each PDF in the folder gets its own CSV in the same folder.

## Optional: Send Output Somewhere Else

You can still provide an output folder if you want:

```powershell
python td_visa_pdf_to_csv.py "C:\Users\Username\Downloads\Visa Statements" --output "C:\Users\Username\Documents\converted-statements"
```

## Notes

- This does not upload anything.
- It expects TD Visa statement PDFs with rows like `JUL 4 JUL 7 MERCHANT $41.40`.
- It reads the year from `STATEMENT DATE:` at the top of the statement.
- By default, the CSV is written beside the PDF.
- If your system uses `python3` instead of `python`, use `python3 td_visa_pdf_to_csv.py ...`.
