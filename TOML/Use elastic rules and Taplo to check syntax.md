Steps
1.Install Python3, VScode with "Bettwer TOML && Python extension" in Windows. You may install via Microsoft Store.
![ecc597d4a0e640d382d66e301f806906.png](../../_resources/ecc597d4a0e640d382d66e301f806906.png)
![89f7269d6f1ddd8dd04f2f01ad74970a.png](../../_resources/89f7269d6f1ddd8dd04f2f01ad74970a.png)
```
python3 --version
pip3 install requests
pip3 install pytoml
```
![baa9b7541156ff20f51d65df04dfcab6.png](../../_resources/baa9b7541156ff20f51d65df04dfcab6.png)

https://www.elastic.co/docs/api/doc/kibana/operation/operation-createrule

https://git-scm.com/downloads/win
Download Git (Windows version) to the machine and Download repo
![927904036257d67a4f4015659a6a7843.png](../../_resources/927904036257d67a4f4015659a6a7843.png)
![2976d9016c650528ad2cfbc23c57224f.png](../../_resources/2976d9016c650528ad2cfbc23c57224f.png)
```
git clone https://github.com/elastic/detection-rules.git
cd .\detection-rules\
pip3 install ".[dev]"
python -m detection_rules --help
python -m detection_rules validate-rule
```
* * *
2.Validate TOML syntax
https://taplo.tamasfe.dev/
![cc467cd4dacfa9b1120aaa2b53f192e6.png](../../_resources/cc467cd4dacfa9b1120aaa2b53f192e6.png)
![ea8b853c300bd2022bafee5f8f4ad36b.png](../../_resources/ea8b853c300bd2022bafee5f8f4ad36b.png)
Unzip and confirm location of taplo.exe
![2db146052adfb25e6110cb82c9550e73.png](../../_resources/2db146052adfb25e6110cb82c9550e73.png)
Navigate to Taplo folder in VScode and run executable.
```
cd C:\Users\Ben\Downloads\taplo-windows-x86_64
.\taplo.exe
```
![a0733498273a0703b89b6b9bfec74fca.png](../../_resources/a0733498273a0703b89b6b9bfec74fca.png)

Now taplo is ready to check any TOML files
To test it, copy any detection rule and put into folder where toplo.exe is located. and run again with this command.
![faf75f7193eed7a8ca5d8e7f6467f5aa.png](../../_resources/faf75f7193eed7a8ca5d8e7f6467f5aa.png)
* * *