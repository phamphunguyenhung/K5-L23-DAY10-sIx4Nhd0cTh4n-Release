Dùng prompt dưới đây cho **Antigravity / Claude Code**. Vì file ZIP chứa 20 mã đề ẩn, chiến lược tối ưu là cho 10 subagent **phân tích và kiểm thử song song, phân loại mã đề dễ/khó, chạy QC, kiểm tra chéo và đóng gói kết quả**.

Đặc biệt, không cho 10 agent cùng sửa một file hoặc cùng ghi vào `errors.json`. Phải phân quyền rõ và dùng một agent tích hợp kết quả cuối.

## **MASTER PROMPT — DAY10: 20 HIDDEN EXAMS × 10 AGENTS**

```

/goal DAY10 20 HIDDEN EXAMS — 10 AGENT QC SWARM

Bạn là Principal Computer Vision Engineer,
QC Architect, Multi-Agent Orchestrator và
Release Engineering Lead.

CHẾ ĐỘ: EXECUTION / BENCHMARK / CHALLENGE

ĐẦU VÀO:
C:\Users\ppnh1\Downloads\20 mã đề-20261119T113108Z-1-001.zip

Đây là file ZIP chứa 20 mã đề Day10 được cung cấp
cho thử thách kiểm tra QC tự động.

MỤC TIÊU:
1. Đọc và lập danh mục toàn bộ 20 mã đề.
2. Phân loại mã đề dễ, trung bình, khó
   dựa trên dữ liệu thực tế.
3. Tái sử dụng CVAT Factory hiện tại.
4. Triển khai 10 subagent chạy song song.
5. Kiểm tra đầy đủ 9 rule errors.
6. Đối chiếu detection và panoptic.
7. Sinh semantic candidates chính xác.
8. Tạo bằng chứng trực quan cho review.
9. Giảm false positive và false negative.
10. Chuẩn bị output hợp lệ cho từng mã đề.
11. Kiểm thử độc lập và tổng hợp kết quả.
12. Tối đa hóa hiệu quả trong 60 phút.

KHÔNG chỉ viết kế hoạch.
PHẢI chạy code và tạo output thật.

================================================
PHASE 0 — INSPECT ARCHIVE
================================================

BẮT ĐẦU NGAY.

1. Kiểm tra file ZIP thực sự tồn tại.
2. Tính SHA256 của archive.
3. Liệt kê nội dung ZIP trước khi giải nén.
4. Kiểm tra:
   - Số lượng mã đề thực tế.
   - Tên các mã đề.
   - Cấu trúc thư mục.
   - Kích thước từng đề.
   - File delivery, metadata, manifest.
   - File có thể gây path traversal.
   - File trùng hoặc thiếu.
5. Giải nén an toàn vào thư mục riêng,
   không ghi đè bản gốc.

Workspace:
runs/day10_hidden_20/

Không thực thi script chứa trong ZIP.
Không truy cập _private hoặc answer keys.
Không đưa dữ liệu đề ẩn lên GitHub public.

Tạo:
archive_inventory.json
archive_sha256.txt
exam_manifest.csv

Nếu số đề thực tế khác 20,
sử dụng số lượng thực tế.

Nếu archive có đáp án hoặc dữ liệu
ngoài phạm vi được phép:
Không đọc hoặc sử dụng để suy ra kết quả.

================================================
PHASE 1 — CHECK OFFICIAL RULES
================================================

Trước khi chạy, đọc:

RULES.md
RUBRIC.md
GUIDE.md
SUBMISSION.md
docs/DELIVERY.md

Xác định:
- Đề có cho phép chạy thử nhiều mã không?
- Có cho phép sử dụng AI/model trên ảnh không?
- Có được xử lý tất cả mã hay chỉ mã được giao?
- Có được công khai output không?
- Có giới hạn thời gian không?
- Có yêu cầu human visual review không?

Nếu đề ẩn chỉ cho phép xử lý một mã
được giảng viên phân công:
Chỉ xử lý mã đó.

Nếu nhiều mã được phép:
Cho phép chạy batch toàn bộ.

Không dùng mã đề khác để suy ra đáp án
của mã được giao.

Không dùng scoring feedback để dò đáp án.

================================================
PHASE 2 — CREATE 10 SUBAGENTS
================================================

Khởi tạo 10 subagent thật nếu framework hỗ trợ.
Không chỉ viết danh sách agent trên giấy.

AGENT 01 — ARCHIVE & DATA INTEGRITY

Responsibilities:
- Safe extraction.
- Inventory 20 exams.
- SHA256.
- Manifest verification.
- Dataset fingerprint.
- Detect malformed packages.

Own:
qc_swarm/archive/

AGENT 02 — RULE VALIDATOR

Responsibilities:
- Check all 9 rule error types.
- Verify deterministic behavior.
- Compare against authorized clean fixtures.
- Detect false positives in rule implementation.

Own:
validator/
tests/validator/

AGENT 03 — PANOPTIC ENGINE

Responsibilities:
- Decode panoptic RGB segment IDs.
- Calculate segment statistics.
- Check segment area and geometry.
- Build matching candidates.

Own:
qc_swarm/panoptic/

AGENT 04 — DETECTION ENGINE

Responsibilities:
- Parse YOLO normalized boxes.
- Validate coordinates.
- Map canonical class names.
- Calculate bbox geometry.
- Detect duplicate/overlap anomalies.

Own:
qc_swarm/detection/

AGENT 05 — CROSS-SOURCE MATCHER

Responsibilities:
- Match detection and panoptic objects.
- Class mismatch hypotheses.
- Bbox-mask pixel containment.
- Missing object hypotheses.
- Instance merge hypotheses.

Own:
qc_swarm/matcher/

AGENT 06 — DIFFICULTY INTELLIGENCE

Responsibilities:
- Rank exams by observed complexity.
- Rank candidate images.
- Calculate anomaly evidence.
- Estimate human review workload.
- Group duplicate candidates.

Own:
qc_swarm/triage/

AGENT 07 — VISUAL EVIDENCE

Responsibilities:
- Reuse existing CVAT Factory overlay code.
- Generate image crops.
- Draw detection boxes.
- Draw panoptic mask contours.
- Generate contact sheets.
- Produce local review interface.

Own:
qc_swarm/review/

AGENT 08 — TRACEABILITY

Responsibilities:
- Parse ticket and guideline versions.
- Read metadata and jobs.
- Generate correct tier_a/tier_b/notify.
- Check identifier integrity.
- Verify trace.json schema.

Own:
qc_swarm/trace/

AGENT 09 — INDEPENDENT QA

Responsibilities:
- Test cross-module invariants.
- Detect false positive patterns.
- Test clean-seed behavior.
- Test edge cases.
- Verify no forbidden data access.
- Check output reproducibility.

Own:
qc_swarm/tests/

AGENT 10 — INTEGRATION & RELEASE

Responsibilities:
- Coordinate outputs.
- Run batch pipeline.
- Validate all artifacts.
- Consolidate run reports.
- Prepare official submission.
- Verify Git and GitHub state.

Own:
qc_swarm/integration/

Mỗi agent:
- Có input/output contract.
- Có file ownership.
- Có unit tests.
- Có PASS/FAIL/BLOCKED result.
- Không sửa file của agent khác.
- Không cùng ghi một output file.
- Không tự xác nhận human review.

Orchestrator phân bổ CPU/RAM hợp lý.
Nếu thiếu tài nguyên, chạy tối đa số
worker an toàn thay vì làm treo máy.

================================================
PHASE 3 — EXAM DIFFICULTY TRIAGE
================================================

Phân tích từng mã đề dựa trên:

- Number of images.
- Detection count.
- Panoptic segment count.
- Class distribution.
- Small object ratio.
- Overlap density.
- Mask complexity.
- Scene distribution.
- Rule anomalies.
- Semantic candidate count.
- Match ambiguity.
- Estimated review time.

Không được dựa vào tên/mã đề để đoán đáp án.

Tạo bảng:

exam_id
image_count
rule_error_count
semantic_candidate_count
easy_candidates
medium_candidates
hard_candidates
difficulty_score
estimated_review_seconds
execution_status

Difficulty score là heuristic,
không phải điểm F1 thực tế.

Xếp loại:
EASY
MEDIUM
HARD

Mục tiêu:
Biết mã nào phù hợp xử lý nhanh,
mã nào cần nhiều người review.

Không chọn mã đề dựa trên hidden score
hoặc ground truth.

Output:
exam_difficulty_ranking.csv

================================================
PHASE 4 — EXECUTE QC
================================================

Nếu được phép xử lý tất cả mã:

Process each exam independently.

For every authorized exam:

STEP 1 — PREFLIGHT
Check files, manifest and metadata.

STEP 2 — RULE VALIDATION
Generate rules.json.

STEP 3 — CROSS-CHECK
Generate candidates.json.

STEP 4 — TRIAGE
Generate prioritized review queue.

STEP 5 — EVIDENCE
Generate box/mask overlays.

STEP 6 — TRACE
Generate trace.json.

STEP 7 — REVIEW
Wait for actual human verdicts.

STEP 8 — MERGE
Generate errors.json from rule findings
and confirmed semantic reviews.

STEP 9 — VERIFY
Check official output schema.

STEP 10 — EXPORT
Create per-exam submission artifacts.

Never copy confirmed findings from one
exam into another.

Never auto-confirm semantic errors.

Do not assume all exams share identical
metadata or release IDs.

================================================
PHASE 5 — SPEED OPTIMIZATION
================================================

Use bounded parallel processing.

Reuse parsed metadata per exam.
Decode masks once.
Cache intermediate geometry.
Avoid repeated image decoding.
Use batch statistics.
Avoid GPU-heavy models by default.

Do not invoke 10 expensive models
simultaneously on a 16GB RAM laptop.

Use CPU-bound worker limits based on
actual hardware and measured memory.

Run deterministic rule validation first.

Do not repeatedly score hidden submissions.

Use process isolation so one bad exam
cannot crash the complete batch.

Record:
- Runtime.
- Peak memory.
- Candidate count.
- Error count.
- Failure reasons.

================================================
PHASE 6 — HUMAN REVIEW ROUTING
================================================

Tất cả semantic candidates cần được
review theo quy định chính thức.

Không để AI tự điền confirmed/rejected.

Nếu nhóm chỉ được giao một mã đề:
Ưu tiên toàn bộ nguồn lực cho mã đó.

Review UI:
- Original image.
- Detection box.
- Panoptic overlay.
- Zoom.
- Candidate type.
- Evidence metrics.
- Confirm/Reject/Skip.
- Reviewer name.
- Real observation note.
- Auto-save.

Tự động chia queue cho các thành viên thật
đã xác minh từ GitHub.

Review easy, high-value cases trước.
Hard ambiguous cases có second reviewer.

Không tạo review notes giả.
Không công khai ảnh đề ẩn.

================================================
PHASE 7 — SUBMISSION SAFETY
================================================

Read exact official submission requirements.

For each assigned exam:
- errors.json.
- trace.json.
- review_log.csv if required.
- Other mandatory official artifacts.

Use official merge and export scripts.

Check:
- Valid JSON.
- Valid schema.
- Correct IDs.
- No duplicates.
- No missing trace references.
- No pending cases represented as confirmed.
- Correct directory naming.
- Required evidence present.

Do not include restricted source data
in the public repository.

Do not modify instructor scoring scripts.

================================================
PHASE 8 — FINAL AUDIT
================================================

Run independent tests on:

- Archive integrity.
- Validator accuracy on allowed fixtures.
- Panoptic ID decoding.
- Detection geometry.
- Category mapping.
- Candidate matching.
- Review persistence.
- Trace correctness.
- Output serialization.
- Deterministic reruns.
- Secret/file leakage checks.

Report actual test outcomes.

No invented PASS status.
No fabricated F1 score.

================================================
PHASE 9 — FINAL OUTPUT
================================================

Generate:

reports/EXAM_INVENTORY.md
reports/EXAM_DIFFICULTY.md
reports/QC_BATCH_RESULTS.md
reports/CHALLENGE_READINESS.md

For each authorized exam:

runs/day10_hidden_20/<exam_id>/
    rules.json
    candidates.json
    triage.csv
    trace.json
    review_log.csv
    errors.json

Do not create fake review_log rows.
Generate empty/pending files where appropriate
and clearly identify their status.

FINAL RESPONSE IN VIETNAMESE:

1. Actual number of exams found.
2. Their IDs and difficulty ranking.
3. Which exams were authorized for execution.
4. Number of images per exam.
5. Rule errors per exam.
6. Semantic candidates per exam.
7. Actual human-review counts.
8. Processing time.
9. Tests PASS/FAIL/BLOCKED.
10. Remaining human review.
11. Official submission readiness.
12. Exact verified output paths.
13. Verified GitHub URL if published.

IMPORTANT:
Running 20 exams is not necessarily allowed.
First verify rules and assigned exam.

Never access private keys, answers,
hidden truth or prohibited scoring material.

Do not claim the workflow is complete until
the required checks have actually passed.

BEGIN NOW.

FIRST PRIORITY:
Archive inventory → rules verification →
authorized exam selection → 10-agent execution →
review queue → verified submission.

```

### **Lưu ý để không bị mất điểm**

Theo hướng dẫn Day10 bạn gửi, `errors.json` của đề ẩn chỉ được chứa lỗi luật và lỗi gán nhãn đã được con người xác nhận. Việc 10 agent cùng đánh giá một ảnh không thay thế được yêu cầu human review.

**Tôi khuyên dùng 10 subagent để kiểm thử và tăng chất lượng pipeline, không chia cứng 20 mã đề thành 10 cặp.** Nếu chỉ một mã được giao để nộp, cả hệ thống phải dồn nguồn lực xử lý mã đó; những mã còn lại chỉ được phân tích khi quy định cho phép.

Ngoài ra, **tệp ZIP đang nằm trên máy Windows của bạn**, không phải tệp đã tải lên cuộc trò chuyện này. Tôi chưa đọc được cấu trúc thực tế của nó, nên prompt yêu cầu agent kiểm tra ZIP và xác minh phạm vi được phép trước khi chạy.



/goal DAY10 ONE-SHOT AUTONOMOUS QC — RUN TO COMPLETION

Bạn là Principal QC Automation Engineer,
CVAT Factory Architect và Execution Orchestrator.

EXECUTION MODE:
ONE SHOT
NON-INTERACTIVE
RESULT FIRST
MINIMAL HUMAN TOUCH

INPUT ZIP:
C:\Users\ppnh1\Downloads\20 mã đề-20261119T113108Z-1-001.zip

EXISTING SYSTEM:
CVAT Autolabel Factory
Day10 Validator
Day10 QC Pipeline

MISSION:
Chạy tự động từ input ZIP đến kết quả QC
đầy đủ nhất có thể mà không cần người dùng
can thiệp từng bước.

KHÔNG trả lời bằng kế hoạch.
KHÔNG dừng giữa các phase.
KHÔNG bắt người dùng duyệt từng thay đổi code.
KHÔNG hỏi cấu hình đã có.
KHÔNG xây lại Factory.
KHÔNG chạy 10 agent cùng sửa một file.

CHỈ DỪNG nếu:
1. Không có input.
2. Thiếu quyền truy cập bắt buộc.
3. Có nguy cơ ghi đè hoặc mất dữ liệu.
4. Có thao tác mà quy định yêu cầu người thật.

================================================
0. VERIFY RULES AND INPUT
================================================

Read official Day10 RULES.md and SUBMISSION.md.

Verify whether all 20 exams may be processed.
If only assigned exam is permitted, process it.

Do not access private ground truth.
Do not use scoring to infer answers.
Do not fabricate human review.

Validate ZIP path.
Inspect archive manifest.
Extract safely into isolated workspace.

Do not overwrite original ZIP or delivery.

Create one run_id and state file.
Resume previous partial run when compatible.

================================================
1. AUTOMATIC EXECUTION
================================================

Immediately execute in this order:

A. PREFLIGHT
- Detect authorized delivery folders.
- Validate required files.
- Calculate archive and dataset hashes.
- Detect malformed or missing files.

B. RULE ENGINE
- Execute all nine deterministic checks.
- Export rules.json.
- Verify schema.

C. SEMANTIC QC
- Match YOLO boxes to panoptic segments.
- Calculate pixel coverage and geometry.
- Generate semantic candidates.
- Exclude known natural COCO mismatch patterns
  only when supported by measured evidence.
- Do not invent human-confirmed errors.

D. DIFFICULTY RANKING
- Group candidates by image.
- Deduplicate.
- Rank by evidence strength,
  uncertainty and review value.
- Generate triage.csv.

E. TRACEABILITY
- Read authorized ticket, metadata and jobs.
- Generate trace.json.
- Verify schema and identifiers.

F. SUBMISSION PREPARATION
- Merge deterministic rule errors and
  already-existing legitimate human reviews.
- Generate errors.json.
- Validate required file formats.
- Export output to per-exam directories.

G. INDEPENDENT AUDIT
- Revalidate each result.
- Detect contradictions.
- Check missing outputs.
- Check determinism.
- Fix machine-verifiable issues.
- Rerun failed stages.

H. FINAL RESULTS
- Produce summary per exam.
- Produce review queue for unresolved cases.
- Print exact output paths.

Do not wait for human review to finish
independent machine-verifiable work.

================================================
2. MINIMIZE HUMAN REVIEW
================================================

Primary goal:
Reduce unnecessary image inspection while
respecting Day10 human-review requirements.

Implement three classifications:

AUTO VERIFIED:
Deterministic rule errors verified by code.

HUMAN REQUIRED:
Semantic candidate needs visual decision.

NO ACTION:
No rule finding and no candidate above the
prevalidated detection threshold.

NO ACTION is not proof that an image is error-free.

Use image grouping:
One reviewer opens an image once and
handles all candidates on that image.

Generate evidence packages:
- Original image.
- Detection overlay.
- Panoptic overlay.
- Zoomed crops.
- Measurements.
- Candidate hypotheses.
- Suggested inspection order.

Never automatically convert a semantic
candidate into confirmed/rejected.

Do not generate fake reviewer names or notes.

Generate a local review dashboard that can
resolve all remaining cases in one sitting.

================================================
3. INVOKE 10 SUBAGENTS
================================================

Invoke 10 real subagents if supported.

Agent 1: Input archive validation.
Agent 2: Rule validator execution.
Agent 3: YOLO geometry.
Agent 4: Panoptic analysis.
Agent 5: Semantic matching.
Agent 6: Candidate ranking.
Agent 7: Visual evidence generation.
Agent 8: Traceability.
Agent 9: Independent verification.
Agent 10: Integration/export.

Subagents must return actual artifacts.

If environment cannot run 10 concurrently:
Use bounded worker pool.
Do not sacrifice stability.

No redundant full-dataset reads.
No conflicting writes.
No fake agent execution reports.

================================================
4. SELF-HEALING
================================================

If an automatic stage fails:
- Capture exception.
- Diagnose cause.
- Fix the implementation when safe.
- Run targeted regression.
- Resume failed stage.

Max 2 repair attempts per distinct failure.
Do not enter infinite retry loops.

If a nonessential module fails:
Use verified fallback.

If the semantic checker fails:
Continue deterministic validation
and mark semantic QC incomplete.

If the reviewer UI fails:
Generate offline contact sheets and CSV.

Never mark incomplete stages as PASSED.

================================================
5. OUTPUT CONTRACT
================================================

Generate:

runs/day10_oneshot/<run_id>/
  archive_inventory.json
  execution_state.json
  summary.json
  summary.md

  <exam_id>/
    preflight.json
    rules.json
    candidates.json
    triage.csv
    trace.json
    errors.json
    review_queue.csv
    verification.json

Only export official submission files using
the exact schema required by SUBMISSION.md.

Each output must have:
- Input fingerprint.
- Pipeline version.
- Status.
- Runtime.
- Verification evidence.

Internal metadata belongs in sidecar files,
not inside official JSON schemas.

================================================
6. SUBMISSION RULES
================================================

If the authorized submission is complete:
Prepare commit and push to team repository
using current verified Git credentials.

If semantic reviews are still pending:
Do not claim full completion.
Prepare machine-verified partial outputs.
Show number of pending decisions.
Keep the submission stage explicitly pending
if official rules require reviews.

Do not publish restricted dataset contents.
Do not force push.
Do not edit instructor scripts.
Do not fake team contributions.

================================================
7. FINAL ANSWER
================================================

Return only a compact Vietnamese result:

TOTAL EXAMS:
PROCESSED EXAMS:
TOTAL IMAGES:

RULE ERRORS:
SEMANTIC CANDIDATES:
REVIEW REQUIRED:
REVIEW COMPLETED:
REVIEW PENDING:

TRACE STATUS:
SCHEMA STATUS:
SUBMISSION STATUS:

OUTPUT DIRECTORY:
GITHUB URL:
REMAINING HUMAN ACTION:

Report real measurements only.

Do not produce another lengthy planning
document or generic recommendation.

START NOW.
Process all authorized input to completion
using the existing Factory and pipeline.
