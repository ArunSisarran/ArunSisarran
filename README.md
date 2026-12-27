```cpp
// arun_sisarran.cpp
#include <iostream>
#include <string>
#include <vector>

using List = std::vector<std::string>;

struct Engineer {
    std::string name    = "Arun Sisarran";
    std::string degree  = "B.A. Computer Science, CUNY Hunter College";
    std::string status  = "recent graduate";
    std::string focus   = "inference engineering";
    std::string website = "https://arunsisarran.vercel.app";

    List experience = {
        "Research Intern @ Microsoft Research",
        "Machine Learning Engineer @ XieResearchGroup",
        "Data Science Fellow @ CUNY Tech Prep",
        "Software Engineering Intern @ MTA",
    };

    List languages = {"Python", "C++", "SQL", "TypeScript", "JavaScript", "Java"};
    List inference = {"vLLM", "LLM Compressor", "Quantization", "KV Caching",
                      "Speculative Decoding", "CUDA"};
    List ml        = {"PyTorch", "Transformers", "TensorFlow", "scikit-learn"};
    List infra     = {"Docker", "Kubernetes", "Redis", "FastAPI",
                      "OpenTelemetry", "AWS", "Google Cloud"};
};

int main() {
    const Engineer arun;
    std::cout << "Hi, I'm " << arun.name << ", a " << arun.status
              << " doing " << arun.focus << "\n"
              << "See my work: " << arun.website << "\n";

    std::string goat = "LeBron James";  // not up for code review
    return 0;
}
```

```console
$ g++ -std=c++17 arun_sisarran.cpp -o arun && ./arun
Hi, I'm Arun Sisarran, a recent graduate doing inference engineering
See my work: https://arunsisarran.vercel.app
```

**[arunsisarran.vercel.app](https://arunsisarran.vercel.app/)** · [LinkedIn](https://linkedin.com/in/arun-sisarran)
