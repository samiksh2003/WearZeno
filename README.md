# WearZeno Code for the clinical trials - This code provides math problems to the user in 9 second increments and does not repeat questions for a single user.
#include <iostream>
#include <string>
#include <vector>
#include <ctime>      // for time(), difftime()
#include <cstdlib>    // for rand(), srand()
#include <cctype>     // for tolower()
#include <limits>     // for numeric_limits
#include <sstream>    // for stringstream

using namespace std;

// Structure to hold a single math problem
struct CRAProblem {
    string expr;   // the math expression shown to the user
    string answer; // numeric answer as string
};

// Trim whitespace from both ends of a string
string trim(const string &s) {
    size_t start = s.find_first_not_of(" \t\r\n");
    if (start == string::npos) return "";
    size_t end = s.find_last_not_of(" \t\r\n");
    return s.substr(start, end - start + 1);
}

// Convert string to lowercase
string toLower(const string &s) {
    string out = s;
    for (size_t i = 0; i < out.size(); ++i) {
        out[i] = (char)tolower((unsigned char)out[i]);
    }
    return out;
}

// Convert int to string (C++98-friendly)
string intToString(int n) {
    stringstream ss;
    ss << n;
    return ss.str();
}

// Simple Fisher–Yates shuffle using rand()
void shuffleProblems(vector<CRAProblem> &problems) {
    srand((unsigned int)time(NULL) ^ (unsigned int)clock()); // better seeding
    int n = (int)problems.size();
    for (int i = n - 1; i > 0; --i) {
        int j = rand() % (i + 1);
        CRAProblem temp = problems[i];
        problems[i] = problems[j];
        problems[j] = temp;
    }
}

// Generate a bunch of addition/subtraction problems with variation
void generateMathProblems(vector<CRAProblem> &problems, int count) {
    problems.clear();
    srand((unsigned int)time(NULL) ^ (unsigned int)clock());

    for (int i = 0; i < count; ++i) {
        CRAProblem p;

        // Randomly choose a pattern:
        // 0: a + b
        // 1: a - b (no negative result)
        // 2: a + b - c (no negative result)
        // 3: a - b + c (no negative result)
        int pattern = rand() % 4;

        int a, b, c, result;
        string expr;

        switch (pattern) {
            case 0: { // a + b
                a = rand() % 51;        // 0–50
                b = rand() % 51;        // 0–50
                result = a + b;
                expr = intToString(a) + " + " + intToString(b);
                break;
            }
            case 1: { // a - b (ensure non-negative)
                a = rand() % 101;       // 0–100
                b = rand() % (a + 1);   // 0–a
                result = a - b;
                expr = intToString(a) + " - " + intToString(b);
                break;
            }
            case 2: { // a + b - c (non-negative)
                a = rand() % 51;        // 0–50
                b = rand() % 51;        // 0–50
                int sum = a + b;        // 0–100
                c = rand() % (sum + 1); // 0–sum
                result = sum - c;
                expr = intToString(a) + " + " + intToString(b)
                       + " - " + intToString(c);
                break;
            }
            default: { // case 3: a - b + c (non-negative-ish, bounded)
                // First make a - b >= 0
                a = rand() % 101;       // 0–100
                b = rand() % (a + 1);   // 0–a
                int temp = a - b;       // 0–100
                // Now choose c so temp + c <= 100 (ish)
                int maxC = 100 - temp;
                if (maxC < 0) maxC = 0;
                c = (maxC > 0) ? (rand() % (maxC + 1)) : 0; // 0–maxC
                result = temp + c;
                expr = intToString(a) + " - " + intToString(b)
                       + " + " + intToString(c);
                break;
            }
        }

        p.expr = expr;
        p.answer = intToString(result);

        problems.push_back(p);
    }
}

int main() {
    vector<CRAProblem> problems;

    // ?? This is the only line that changed: now generate 1000
    generateMathProblems(problems, 1000);

    if (problems.empty()) {
        cerr << "No problems generated.\n";
        return 1;
    }

    cout << "Generated " << problems.size()
         << " single math problems (addition/subtraction).\n";

    // Shuffle so each participant gets a different random order and no repeats.
    shuffleProblems(problems);

    int maxQuestions = (int)problems.size(); // e.g., 1000
    int defaultQuestions = maxQuestions < 27 ? maxQuestions : 27;

    cout << "How many questions would you like to use for this test? (1–"
         << maxQuestions << ", default = " << defaultQuestions << "): ";
    int nQuestions;
    if (!(cin >> nQuestions) || nQuestions <= 0 || nQuestions > maxQuestions) {
        nQuestions = defaultQuestions;
        cout << "Using default: " << nQuestions << " questions.\n";
    }

    // Consume leftover newline before using getline()
    cin.ignore(numeric_limits<streamsize>::max(), '\n');

    const int TIME_LIMIT_SECONDS = 9; // per-question limit

    int correctCount = 0;
    int attempted = 0;

    time_t testStart = time(NULL);

    for (int i = 0; i < nQuestions; ++i) {
        const CRAProblem &p = problems[i];

        cout << "\nQuestion " << (i + 1) << " of " << nQuestions << ":\n";
        cout << "  " << p.expr << "\n";
        cout << "You have approximately " << TIME_LIMIT_SECONDS
             << " seconds to answer.\n";
        cout << "Your answer (number): ";

        time_t qStart = time(NULL);

        string userAnswer;
        getline(cin, userAnswer);

        time_t qEnd = time(NULL);
        double elapsed = difftime(qEnd, qStart);

        userAnswer = trim(userAnswer);
        string userNorm = toLower(userAnswer);
        string ansNorm = toLower(p.answer);

        attempted++;

        if (elapsed > TIME_LIMIT_SECONDS) {
            cout << "Time's up! You took " << elapsed
                 << " seconds. This question is marked incorrect.\n";
            cout << "Correct answer was: " << p.answer << "\n";
            continue;
        }

        if (userNorm == ansNorm) {
            correctCount++;
            cout << "Correct! (" << elapsed << " seconds)\n";
        } else {
            cout << "Incorrect. (" << elapsed << " seconds)\n";
            cout << "Correct answer was: " << p.answer << "\n";
        }
    }

    time_t testEnd = time(NULL);
    double totalTime = difftime(testEnd, testStart);

    cout << "\n=== Test Summary ===\n";
    cout << "Questions attempted: " << attempted << "\n";
    cout << "Correct answers:      " << correctCount << "\n";
    cout << "Accuracy:            ";
    if (attempted > 0) {
        cout << (100.0 * correctCount / attempted) << "%\n";
    } else {
        cout << "0%\n";
    }
    cout << "Total test time:     " << totalTime << " seconds\n";

    return 0;
}

