#Unified Web Vulnerability Scanner
A report aggregator for web vulnerability scanning. It runs (or reads the output of) several open-source scanners and merges everything into one de-duplicated, severity-ranked report in HTML, JSON and CSV.

Built as a project for Ethical Hacking and Penetration Testing.

Legal notice: Only scan systems you own or have written permission to test. Unauthorized scanning is illegal. The authors accept no responsibility for misuse.

Why this project?

Every scanner has different coverage and different false positives. Reading four separate reports is slow, and the same issue is often reported several times in different formats. This tool:

converts every scanner's output into one common format,
maps all severities onto one scale,
merges duplicates and shows which tools agreed (a simple confidence signal),
produces a single report you can hand to a client or instructor.
Supported scanners
Tool	Purpose	Input format
OWASP ZAP	Web application scanning (DAST)	JSON (-J)
Nikto	Web server misconfigurations and known files	JSON (-Format json)
Nmap	Port and service detection, NSE vuln scripts	XML (-oX)
Nuclei	Template-based CVE and misconfiguration checks	JSONL (-jsonl)
Features
Two modes: scan runs the installed scanners for you, ingest builds a report from existing output files.
Severity normalization: ZAP risk codes, Nuclei labels and Nmap CVSS scores all map to Critical / High / Medium / Low / Info.
De-duplication: findings with the same CWE (or title) at the same host and path are merged.
Corroboration: findings reported by more than one tool are marked in the report.
Three output formats: interactive HTML, JSON and CSV.
No dependencies: standard library only.
Safety gate: scan refuses to run without --authorized.
Fault tolerant: a missing scanner or a malformed report is skipped with a warning.
How it works
 target --> runners.py --> raw reports --> parsers.py --> Finding objects
                                                             |
                              normalize.py (merge, de-duplicate, worst severity wins)
                                                             |
                                    report.py --> report.html / report.json / report.csv
Project structure
unified-vuln-scanner/
├── README.md
└── scanner/
    ├── unified_scanner.py     # command-line interface
    ├── vulnagg/
    │   ├── models.py          # Finding model and severity mapping
    │   ├── parsers.py         # one parser per scanner
    │   ├── normalize.py       # merge and de-duplication
    │   ├── runners.py         # runs the external scanners
    │   └── report.py          # HTML, JSON and CSV writers
    ├── samples/               # fictional demo output for each scanner
    └── tests/                 # unit tests
Installation
bash
git clone https://github.com/Mrphysco06/unified-vuln-scanner.git
cd unified-vuln-scanner/scanner

All commands below are run from inside the scanner/ folder.

Requires Python 3.8 or newer. No pip install is needed.

Install the scanners you want to use (Debian, Ubuntu, Kali):

bash
sudo apt update
sudo apt install -y nikto nmap nuclei

# ZAP through Docker (used automatically if zap-baseline.py is not on your PATH)
docker pull ghcr.io/zaproxy/zaproxy:stable

# Optional: CVE lookups in Nmap
sudo git clone https://github.com/vulnersCom/nmap-vulners /usr/share/nmap/scripts/vulners
sudo nmap --script-updatedb

Scanners that are not installed are skipped, so you can start with just one or two.

Usage

Run these from the scanner/ directory.

1. Try it with the bundled sample data
bash
python3 unified_scanner.py ingest \
    --zap samples/zap.json --nikto samples/nikto.json \
    --nmap samples/nmap.xml --nuclei samples/nuclei.jsonl \
    --target http://lab.local -o output

xdg-open output/report.html
2. Build a report from your own scanner output
bash
python3 unified_scanner.py ingest --nikto my_nikto.json --nmap my_nmap.xml -o output

Use only the options for the tools you have.

3. Run scanners and report in one step
bash
python3 unified_scanner.py scan -t http://localhost:3000 --tools nikto,nmap,nuclei --authorized
Option	Description
-t, --target	Target URL or host
--tools	Comma-separated list: zap,nikto,nmap,nuclei (default: all)
--timeout	Per-tool timeout in seconds (default 1800)
-o, --output	Output folder (default output)
--authorized	Required. Confirms you have permission to test the target
Output
output/
├── report.html    # summary cards, severity bar, filters, expandable details
├── report.json    # machine-readable
└── report.csv     # for spreadsheets

Example console output:

[+] zap        3 raw results
[+] nikto      3 raw results
[+] nmap       4 raw results
[+] nuclei     2 raw results
[+] 12 raw -> 11 unique findings
Safe practice targets

Use these legal, intentionally vulnerable targets in a local VM or container:

bash
docker run -d -p 3000:3000 bkimminich/juice-shop     # OWASP Juice Shop, http://localhost:3000
DVWA
OWASP WebGoat
Metasploitable 2
http://testphp.vulnweb.com (public test site)
Running the tests
bash
cd scanner
pip install pytest
pytest tests/
Troubleshooting
Problem	Fix
apt returns 404 errors	Run sudo apt update first, then retry
Docker: permission denied	sudo usermod -aG docker $USER, then log out and back in
ZAP cannot write its report	chmod 777 output before scanning
Nuclei rejects -jsonl	Update Nuclei, or change the flag to -json in scanner/vulnagg/runners.py
Nmap shows no CVEs	Install the vulners script (see Installation)
Limitations
Nikto has no severity ratings, so its severity is a keyword-based guess.
No authenticated scanning.
De-duplication is based on CWE/title and host/path, so near-duplicates may remain.
Scanner output can contain false positives. Verify every finding manually before reporting it.
Roadmap
[ ] OWASP Top 10 category mapping
[ ] CVSS and EPSS enrichment
[ ] PDF export
[ ] Authenticated ZAP scans
[ ] Parsers for Nessus, Wapiti and Trivy
[ ] Scan comparison (what was fixed since last time)
[ ] SARIF and DefectDojo export
Adding a new scanner
Write a parse_yourtool(path) function in scanner/vulnagg/parsers.py that returns a list of Finding objects.
Register it in the PARSERS dictionary.
Optionally add a runner in scanner/vulnagg/runners.py and register it in RUNNERS.
Contributing

Pull requests are welcome. Please open an issue first to discuss larger changes.

License

MIT License. See LICENSE.

Disclaimer

This software is provided for educational purposes and authorized security testing only. You are responsible for complying with all applicable laws. Do not use it against systems without explicit written permission.

Author

@Mrphysco06
