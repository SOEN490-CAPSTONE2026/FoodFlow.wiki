The biggest risk in our project would be having low delivery quality, whether that be coordination failures between donor and receiver, spoiled food being delivered, or race conditions. Precautions have been taken in implementation to counteract these situations as much as possible to eliminate the risk of low quality deliveries, ensuring that the donation process is smooth for both sides. 

For scheduling surplus posts, the SurplusPostSchedulerService contains important features that let us track the post status. A 6-digit OTP code is generated for every post so that only authorized pickups occur:

```
 private String generateOtpCode() {
        int otp = 100000 + random.nextInt(900000); // 6-digit number
        return String.valueOf(otp);
    }
```
Logic which updates posts that are ready to pickup and also marks posts as NOT_COMPLETED that were scheduled for pickup but not picked up is also present, and was implemented in issue #42 (Audit Logging) in the same class. Race conditions are dealt with in the ClaimService.java class where a post cannot be claimed if it already exists:

```
@Transactional
    public ClaimResponse claimSurplusPost(ClaimRequest request, User receiver) {
        // Fetch and lock the surplus post to prevent concurrent claims
        SurplusPost surplusPost = surplusPostRepository.findById(request.getSurplusPostId())
            .orElseThrow(() -> new RuntimeException("Surplus post not found"));

        if (surplusPost.getStatus() != PostStatus.AVAILABLE &&
            surplusPost.getStatus() != PostStatus.READY_FOR_PICKUP) {
            throw new RuntimeException("This post is no longer available for claiming");
        }

        // Check if already claimed (race condition prevention)
        if (claimRepository.existsBySurplusPostIdAndStatus(
                surplusPost.getId(), ClaimStatus.ACTIVE)) {
            throw new RuntimeException("This post has already been claimed");
        }
```
Atomic updates are made so that posts are changed from AVAILABLE to CLAIMED within the same transaction, in the same function, claimSurplusPost. These additions were made in issue #72, for US 8.1 - Update Donation Status.

These changes minimize our biggest risk, which is having low quality deliveries which could be claims with coordination problems or race conditions.


